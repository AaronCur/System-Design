# Integration Design: API Design

*HelloInterview "System Design in a Hurry": Core Concepts, API Design. Week 1 of the combined plan: resources, HTTP semantics, error contracts, pagination, idempotency and versioning. In a general system design round the API is a 5-minute step. In SE, Integration and FDE rounds the API is often the whole conversation, because the customer is the one calling it.*

---

## 0. Where This Fits in the Interview

The HLD delivery framework (see `Core Building Blocks.md` section 0) has an API step between core entities and the high-level design. How much weight it carries depends on the role:

| Round type | How much the API matters | What the interviewer is listening for |
|---|---|---|
| General system design | ~5 minutes, then move on | A reasonable set of endpoints; don't gold-plate it |
| Integration design (Integration Engineer, SE) | Most of the round | Idempotency, errors, pagination, versioning, auth, what the customer has to build |
| Customer troubleshooting | The API contract *is* the evidence | Can you read a status code, a header or a payload and explain what went wrong? |
| FDE practical build | You consume someone else's API | Do you page correctly, retry safely and handle errors? |

**The rule for this file:** design the API from the caller's side. Every choice should make the customer's integration easier to get right and harder to get wrong.

---

## 1. Resource Modelling

Resources are nouns; HTTP methods are the verbs.

| Do | Don't |
|---|---|
| `POST /bookings` | `POST /createBooking` |
| `GET /customers/{id}/bookings` | `GET /getBookingsForCustomer?id=` |
| `POST /payments/{id}/capture` | `PATCH /payments/{id}` with `{"action":"capture"}` |

- **Nest only one level deep** when there's a real ownership relationship (`/customers/{id}/bookings`). Beyond that, use top-level resources with filters (`/bookings?customer_id=`).
- **State transitions are sub-resources.** `capture`, `refund` and `cancel` are actions with their own rules and audit trail, so give them their own endpoints rather than hiding them in a generic update.
- **IDs are opaque strings** with a type prefix where you can (`bk_8f3a...`). Callers can't guess them, and support can tell what an ID is at a glance.

---

## 2. HTTP Methods and Idempotency

An operation is **idempotent** if doing it twice leaves the server in the same state as doing it once. This matters because networks fail *after* the server has done the work, and the client can't tell.

| Method | Use for | Safe | Idempotent | Retry blindly? |
|---|---|---|---|---|
| GET | Read | Yes | Yes | Yes |
| PUT | Replace a whole resource at a known URL | No | Yes | Yes |
| DELETE | Remove | No | Yes | Yes (second call returns 404 or 204) |
| PATCH | Partial update | No | Depends (`set x=5` yes, `increment x` no) | Only if you know it's a "set" |
| POST | Create, or trigger an action | No | **No** | **Only with an idempotency key** (section 5) |

---

## 3. Status Codes and the Error Contract

Status codes tell the caller **whether to retry**. That's the most useful thing an error can do for an integrator.

| Code | Meaning | Caller should |
|---|---|---|
| 200 / 201 / 204 | OK / created / no content | Carry on |
| 202 | Accepted, processing async | Poll the status URL or wait for a webhook |
| 400 | Malformed request | Fix the request; don't retry |
| 401 | Not authenticated | Refresh the token, then retry once |
| 403 | Authenticated but not allowed | Don't retry; check permissions or scopes |
| 404 | Not found | Don't retry |
| 409 | Conflict (state clash, or duplicate idempotency key with a different body) | Re-read state, then decide |
| 422 | Valid JSON, but breaks a business rule | Fix the data; don't retry |
| 429 | Rate limited | Wait for `Retry-After`, then retry with backoff |
| 500 / 502 / 503 / 504 | Server or upstream problem | Retry with exponential backoff and jitter, **with an idempotency key** |

**One error shape for every endpoint.** RFC 9457 (Problem Details) is a good default:

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "The card was declined for insufficient funds.",
  "code": "card_declined",
  "request_id": "req_7Hk2..."
}
```

- `code` is a stable, machine-readable string the customer can branch on. Messages change; codes shouldn't.
- `request_id` is the single most useful field for support: the customer quotes it and you find the logs.

---

## 4. Pagination

| | Offset (`?offset=100&limit=50`) | Cursor (`?starting_after=bk_123&limit=50`) |
|---|---|---|
| How it works | Skip N rows | Start after a known item |
| Jump to page 7 | Yes | No |
| Stable when rows are added or removed | **No**: items are skipped or duplicated | Yes |
| Cost on deep pages | Grows with the offset (DB still scans skipped rows) | Constant (index seek) |
| Good for | Admin UIs, small tables | Public APIs, syncs, anything a machine pages through |

**Default to cursor pagination for integration APIs.** A customer syncing data page by page will otherwise miss or double-process records whenever data changes mid-sync.

Response shape (similar to Stripe's list endpoints):

```json
{
  "data": [ { "id": "bk_101" }, { "id": "bk_102" } ],
  "has_more": true,
  "next_cursor": "bk_102"
}
```

- Order by something unique and stable (creation time plus ID), or the cursor is ambiguous.
- Cap `limit` (e.g. max 100) so one caller can't ask for everything.

---

## 5. Idempotency Keys

**Problem:** the client sends `POST /payments`, the server charges the card, and the response is lost in a timeout. The client retries. Without protection, the customer is charged twice.

**Fix:** the client generates a unique key per *logical* operation and sends it on every retry.

```http
POST /payments
Idempotency-Key: 4f1c2a9e-6b2d-4c1e-9f3a-...
```

**Server flow:**

1. Look up the key (scoped to the caller's account).
2. **Not seen** → store the key as "in progress", do the work, store the response, return it.
3. **Seen and complete** → return the stored response. Don't run the operation again.
4. **Seen and in progress** → return 409 so the client backs off and retries later.
5. **Same key, different request body** → reject with 409 or 422. That's a client bug, and silently returning the old result would hide it.

```java
@PostMapping("/payments")
public ResponseEntity<PaymentResponse> create(
        @RequestHeader("Idempotency-Key") String key,
        @RequestBody PaymentRequest request,
        @AuthenticationPrincipal Account account) {

    return idempotencyStore.find(account.id(), key)
        .map(saved -> saved.matches(request)
                ? ResponseEntity.status(saved.status()).body(saved.body())
                : ResponseEntity.status(409).<PaymentResponse>build())
        .orElseGet(() -> {
            idempotencyStore.markInProgress(account.id(), key, request); // unique constraint on (account, key)
            PaymentResponse result = paymentService.charge(request);
            idempotencyStore.complete(account.id(), key, 201, result);
            return ResponseEntity.status(201).body(result);
        });
}
```

- The **unique constraint** on `(account_id, key)` is what makes this safe under concurrency, not the `find` check.
- Keep keys for a bounded time (Stripe documents 24 hours), then expire them.
- This is the same idea as the consumer-side dedupe in the async and events notes: **at-least-once delivery plus idempotency** is how real systems get "effectively once".

---

## 6. Versioning

**Breaking changes need a new version. Additive ones don't.**

| Non-breaking (ship any time) | Breaking (needs a version) |
|---|---|
| New endpoint | Removing or renaming a field |
| New optional request field | Making an optional field required |
| New field in a response | Changing a field's type or meaning |
| New enum value *if* clients were told to expect unknown values | Changing error codes or status codes |

| Approach | Example | Trade-off |
|---|---|---|
| URL path | `/v1/bookings` | Obvious and easy to route; big-bang jumps between versions |
| Header | `Api-Version: 2026-11-01` | Clean URLs; easy to forget in a client |
| Account-pinned dated versions (Stripe's model) | Each account is pinned to the version it first used; it can override per request | Customers never break by surprise; you maintain transformation layers between versions |

**Interview line:** "Customers integrate once and then don't touch the code for years, so I'd make breaking changes opt-in. Pin each account to a version, publish a changelog, and give a long deprecation window with warnings in a response header."

---

## 7. The Smaller Things Worth Mentioning

- **Filtering and sorting:** `?status=confirmed&created_after=2026-01-01&sort=-created_at`.
- **Expansion:** `?expand=customer` returns the related object inline, which saves the caller N extra requests.
- **Rate-limit headers:** `RateLimit-Limit`, `RateLimit-Remaining` and `Retry-After` on 429s, so well-behaved clients can slow down before they're blocked.
- **Timestamps:** ISO 8601 in UTC, or Unix seconds. Never a local time without an offset.
- **Money:** integer minor units plus a currency (`"amount": 1999, "currency": "eur"`). Never floats.

---

## 8. REST vs RPC vs GraphQL vs gRPC

| Style | Good for | Watch out for |
|---|---|---|
| REST + JSON | Public and partner APIs; the default for integrations | Over- or under-fetching; lots of round trips for nested data |
| GraphQL | Frontends that need flexible, nested reads | Caching, rate limiting by cost, N+1 resolvers |
| gRPC | Internal service-to-service calls with low latency and strict contracts | Not browser-friendly; harder for customers to debug |
| Webhooks (outbound) | Telling the customer something happened | Delivery, retries and ordering: see the async and events notes |

**Default answer for a customer-facing integration:** REST + JSON for requests, webhooks for events.

---

## 9. The Customer-Facing Angle (SE and Integration Rounds)

The technical answer gets you to "solid". This is what gets you to "strong" in a customer-facing role:

- **Developer experience is part of the design.** Mention docs, a sandbox with test keys, SDKs in the customer's language, and copy-pasteable examples.
- **Say what the customer has to own.** "You'll need to store our booking ID against your order ID, generate an idempotency key per checkout attempt, and handle 429s with backoff."
- **Think about debugging from day one.** Request IDs, a request log in the dashboard, and clear error codes reduce support tickets more than anything else.
- **Bring real experience.** Connect each choice to your work: errors and contracts between DAFM services, and versioning during the WebLogic to OpenShift migration.

---

## 10. Worked Example: Bookings API

**Prompt:** "A partner wants to create and manage bookings on our platform from their own system."

> **Stop here.** Set a 20-minute timer and design it out loud before reading on. Then compare your answer with the one below and grade it against section 11.

This answer follows the delivery framework order, and is written the way you'd say it in the room. Timings are for a 45-minute integration round where the API is most of the conversation.

### 10.1 Requirements (~5 min)

**Clarifying questions, with the answers this example assumes:**

| Question | Assumed answer | Why it changes the design |
|---|---|---|
| What is being booked? | Time slots on a resource (a room, a practitioner, a vehicle) | Slots can run out, so double-booking is the main business risk |
| How many partners, how much traffic? | ~200 partners; peaks of a few hundred creates per second | Per-partner rate limits; nothing exotic needed at this scale |
| Do partners create bookings only, or also read and change them? | Create, read, cancel, reschedule | Defines the endpoint set |
| Can bookings change on our side? | Yes: we can cancel (e.g. the resource becomes unavailable) | Partners must be told: webhooks |
| Do partners sync all their bookings? | Yes, a nightly reconciliation | Needs a reliable list endpoint: cursor pagination |
| Is payment part of this? | No, the partner takes payment | Keeps payment out of scope; say so explicitly |

**Functional:** check availability; create a booking; read one; list them; cancel; reschedule; be notified of changes.

**Non-functional:**
- **No double bookings**, and no duplicate bookings from retries. This is the one to say first.
- Partners integrate once and don't touch the code for years, so **no surprise breaking changes**.
- Easy to debug from the partner's side: clear errors, request IDs.
- Fair use between partners: one partner's bad loop can't hurt the others.

**Out of scope (say it out loud):** payments, the end-user UI, partner onboarding.

### 10.2 Core entities (~2 min)

- **Partner:** the API client. Owns credentials, rate limits and a webhook endpoint.
- **Resource:** the thing being booked.
- **Slot:** a bookable time window on a resource.
- **Booking:** a partner's claim on a slot. Has a status: `confirmed` → `cancelled`, with `rescheduled` handled as a change to the slot.
- **Webhook event:** a record of a change, delivered to the partner.

### 10.3 API (~15 min)

```
GET    /v1/availability?resource_id=&from=&to=     list open slots
POST   /v1/bookings                                create          (Idempotency-Key required)
GET    /v1/bookings/{id}                           read
GET    /v1/bookings?status=&updated_after=&cursor= list, cursor-paginated
POST   /v1/bookings/{id}/reschedule                change the slot (Idempotency-Key required)
POST   /v1/bookings/{id}/cancel                    cancel          (Idempotency-Key required)
```

**Create:**

```http
POST /v1/bookings
Authorization: Bearer <partner access token>
Idempotency-Key: 9b2f6c1e-0d4a-4e8b-a1c3-...
Content-Type: application/json

{
  "slot_id": "slot_4Qx...",
  "customer": { "name": "Siobhán Byrne", "email": "siobhan@example.com" },
  "external_reference": "partner-order-88213",
  "metadata": { "channel": "mobile-app" }
}
```

```http
201 Created
Location: /v1/bookings/bk_8f3a...

{
  "id": "bk_8f3a...",
  "status": "confirmed",
  "slot": { "id": "slot_4Qx...", "resource_id": "res_2Lm...", "start": "2027-01-14T09:00:00Z", "end": "2027-01-14T09:30:00Z" },
  "customer": { "name": "Siobhán Byrne", "email": "siobhan@example.com" },
  "external_reference": "partner-order-88213",
  "metadata": { "channel": "mobile-app" },
  "created_at": "2026-12-09T17:52:11Z",
  "updated_at": "2026-12-09T17:52:11Z"
}
```

**Why each choice (say these, they're what the interviewer is listening for):**

- **`external_reference`** lets the partner store their own order ID on our booking, so both sides can match records without keeping a mapping table. It's also searchable when their support team calls ours.
- **`metadata`** is a free-form bag of strings for the partner's own use. Cheap to add, and it saves a whole class of feature requests.
- **Idempotency-Key on every POST.** If the create times out and the partner retries, they get the original booking back, not a second one (section 5).
- **`cancel` and `reschedule` are `POST` sub-resources, not `DELETE` or `PATCH`.** A cancelled booking still exists (for history, refunds and the partner's records), and each transition has its own rules, such as a cancellation cut-off. `DELETE` would imply it's gone.
- **`/v1` in the URL** for the obvious major version, plus account-pinned dated versions for smaller changes if they ask (section 6).
- **`updated_after` on the list** is what makes the nightly reconciliation cheap: the partner only pages through what changed.
- **Timestamps in UTC ISO 8601**, IDs opaque and prefixed.

**List (for the reconciliation sync):**

```http
GET /v1/bookings?updated_after=2026-12-08T00:00:00Z&limit=100&cursor=bk_7Zq...

200 OK
{
  "data": [ { "id": "bk_8f3a...", "status": "confirmed", "...": "..." } ],
  "has_more": true,
  "next_cursor": "bk_8f3a..."
}
```

Order by `(updated_at, id)` so the cursor is unambiguous, and cap `limit` at 100.

### 10.4 Errors (~3 min)

One shape everywhere (RFC 9457, section 3), with a stable `code` the partner can branch on:

| Situation | Status | `code` | Partner should |
|---|---|---|---|
| Slot taken between their availability check and the create | 409 | `slot_unavailable` | Re-fetch availability and offer another slot |
| Past the cancellation cut-off | 422 | `cancellation_window_closed` | Show the customer the policy; don't retry |
| Same Idempotency-Key, different body | 422 | `idempotency_key_reused` | Fix the bug: one key per logical attempt |
| Same key still being processed | 409 | `request_in_progress` | Back off and retry with the same key |
| Booking belongs to another partner | 404 | `not_found` | Don't retry (404, not 403, so we don't confirm it exists) |
| Too many requests | 429 | `rate_limited` | Wait for `Retry-After`, then back off |
| Our side failed | 5xx | `internal_error` | Retry with backoff **and the same Idempotency-Key** |

```json
{
  "type": "https://api.example.com/errors/slot-unavailable",
  "title": "Slot unavailable",
  "status": 409,
  "detail": "Slot slot_4Qx... was booked by another request.",
  "code": "slot_unavailable",
  "request_id": "req_7Hk2..."
}
```

### 10.5 Webhooks (~3 min)

We need to tell partners about changes they didn't make. Events: `booking.rescheduled` and `booking.cancelled`, plus `booking.created` if the partner's bookings can also be made through another channel (such as our own app).

```json
{
  "id": "evt_1Ab...",
  "type": "booking.cancelled",
  "created_at": "2026-12-10T08:15:02Z",
  "data": { "booking_id": "bk_8f3a...", "status": "cancelled", "cancelled_by": "platform", "reason": "resource_unavailable" }
}
```

- **Signed** with a per-partner secret (HMAC header), so the partner can verify it came from us.
- **At-least-once delivery** with retries and backoff, so the partner must **dedupe on `evt_` id**.
- **Order isn't guaranteed.** Either the partner compares `updated_at`, or the payload stays thin and they `GET` the booking for the latest state. The thin payload is the safer default.
- Webhooks can still be missed, which is why the nightly `updated_after` sync exists: webhooks for speed, the list for correctness.

The full delivery design (queues, retries, DLQ) is the Week 4 prompt, so name it here and move on.

### 10.6 High-level design (~5 min)

Keep it short. In this round the API is the design.

```
Partner ──HTTPS──▶ API gateway ──▶ Booking service ──▶ Postgres
                   (auth, rate      │                  (bookings, slots,
                   limits, request  │                   idempotency keys,
                   IDs)             ▼                   outbox)
                              Outbox ──▶ Webhook dispatcher ──▶ Partner endpoint
```

- **The gateway** handles OAuth2 client credentials (one client per partner), per-partner rate limits and request IDs.
- **No double booking:** a unique constraint on `slot_id` for active bookings (or `SELECT ... FOR UPDATE` on the slot row) inside the same transaction as the insert. The second request loses and gets the 409.
- **Transactional outbox:** the booking row and its event are written in one transaction, so we never confirm a booking without emitting the event, or the other way round. The dispatcher reads the outbox and delivers.

### 10.7 Deep dives to offer (~10 min)

Offer two or three and let the interviewer pick:

1. **Idempotency under concurrency.** Unique `(partner_id, idempotency_key)`; store the response; same key with a different body is a client bug (section 5).
2. **Double-booking race.** Two partners book the last slot at the same time: constraint or row lock, the loser gets `slot_unavailable`. Mention short holds (`POST /v1/holds` with a TTL) if partners need time to take payment before confirming.
3. **Reconciliation.** Webhooks plus the `updated_after` sync, and what the partner does when they disagree (our record wins; they update theirs).
4. **Versioning and deprecation.** Additive changes ship any time; breaking changes go behind a new version with a long deprecation window and a `Deprecation` header.
5. **Auth.** OAuth2 client credentials per partner, scopes such as `bookings:write`, rotating secrets (Week 2).
6. **Rate limits.** Per partner, token bucket, `RateLimit-*` headers and `Retry-After` (Week 5).

### 10.8 What the partner has to build (the "strong" part)

Close by saying this out loud. It's what separates a solid answer from a strong one in an SE or integration round:

- Store our `bk_` ID against their order ID (or rely on `external_reference`).
- Generate one Idempotency-Key per booking attempt, and reuse it on every retry of that attempt.
- Handle `slot_unavailable` in their UI by offering another slot.
- Back off on 429 and 5xx.
- Verify webhook signatures and dedupe on event ID.
- Run the nightly reconciliation.

And what we give them to make that easy: a sandbox with test keys, docs with copy-pasteable examples, a request log in the partner dashboard searchable by `request_id`, and a changelog.

### 10.9 Common mistakes to check your answer against

- Jumping to endpoints without asking what's being booked or whether we can change bookings.
- `POST /createBooking` style verbs in URLs.
- No idempotency on create, or a key that's regenerated on every retry.
- `DELETE /bookings/{id}` for cancel.
- Offset pagination for the sync.
- A different error shape per endpoint, or only a message with no machine-readable code.
- Forgetting that we can change bookings too, so no webhooks.
- Spending 15 minutes on databases and scaling when the interviewer wanted the contract.

---

## 11. Level Expectations

- **Mid-level:** sensible resource names and methods; knows the main status codes.
- **Senior:** idempotency keys on POSTs unprompted; cursor pagination with a reason; a consistent error contract; a versioning strategy; names what the customer must build.
- **Staff / strong SE:** designs for the customer's whole lifecycle (onboarding, sandbox, debugging, deprecation) and ties API choices to support load and churn risk.

---

## 12. Suggested Resources

- HelloInterview: [Core Concepts: API Design](https://hellointerview.com/learn/system-design/core-concepts/api-design). This file follows it, with an integration slant.
- HelloInterview: [Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction). Where the API step sits.
- Stripe API reference: the pagination, errors, idempotent requests and versioning sections. The best public example of an integration-first API.
- HelloInterview: Ticketmaster problem breakdown. A full worked design with a booking API, aimed at a general scaling round; useful for the seat-contention deep dive in 10.7.
- RFC 9457: Problem Details for HTTP APIs. The error shape in section 3.
- Cross-reference: `Core Building Blocks.md` section 0 for the HLD delivery framework.
- Cross-reference: `LLD/Problem Breakdowns/Rate Limiter`, where the algorithms behind 429s live (Week 5).

---

## 13. Self-Test — Multiple Choice

<details>
<summary>Q1: A client's POST /payments times out. The server may or may not have charged the card. What makes a retry safe?</summary>

**A)** Retrying with a longer timeout
**B)** Switching the endpoint to PUT
**C)** Sending the same Idempotency-Key on the retry, so the server returns the stored result if it already did the work
**D)** Calling GET /payments first to check

**Answer: C** — B changes the semantics without solving the problem, and D races with the in-flight request. The idempotency key lets the server detect the retry and replay the original response.
</details>

<details>
<summary>Q2: A partner syncs all bookings nightly with ?offset=&limit=. They report occasional missing and duplicated bookings. What's the cause and fix?</summary>

**A)** Their network is unreliable; add retries
**B)** Rows inserted or deleted during the sync shift the offsets; switch to cursor pagination ordered by a stable unique key
**C)** The page size is too small; raise the limit to 1,000
**D)** The database needs a read replica

**Answer: B** — offset pagination isn't stable while data changes. A cursor anchors each page to a specific item.
</details>

<details>
<summary>Q3: Which change is breaking?</summary>

**A)** Adding a new optional field to a response
**B)** Adding a new endpoint
**C)** Renaming `customer_id` to `client_id` in a response
**D)** Adding a new optional query parameter

**Answer: C** — every existing client reading `customer_id` breaks. The others are additive.
</details>

<details>
<summary>Q4: A request is well-formed JSON, but the booking date is in the past. Best status code?</summary>

**A)** 400
**B)** 404
**C)** 422
**D)** 500

**Answer: C** — the request parsed fine but breaks a business rule. 400 is for malformed requests. (Some APIs use 400 for both; what matters most is a clear, stable error `code`.)
</details>

<details>
<summary>Q5: A client retries with the same Idempotency-Key but a different amount. What should the server do?</summary>

**A)** Process the new amount
**B)** Return the original response silently
**C)** Reject it (409 or 422), because reusing a key with a different body is a client bug
**D)** Refund the first payment and charge the new amount

**Answer: C** — silently replaying hides a real bug, and processing it defeats the purpose of the key.
</details>

<details>
<summary>Q6: What is the main reason to include a request_id in every response?</summary>

**A)** It makes responses cacheable
**B)** It lets the customer quote one value so support can find the exact request in the logs
**C)** It is required by HTTP
**D)** It replaces the idempotency key

**Answer: B** — it's the cheapest way to cut debugging time on both sides of an integration.
</details>

<details>
<summary>Q7: Which approach best avoids surprising existing customers with breaking changes?</summary>

**A)** Ship changes to /v1 and email customers
**B)** Pin each account to the version it integrated against, let it opt in to newer versions, and publish a changelog with a deprecation window
**C)** Never change the API
**D)** Use GraphQL so versioning isn't needed

**Answer: B** — customers rarely revisit integration code, so changes should be opt-in. This is Stripe's model.
</details>
