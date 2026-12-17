# 01 Bookings API

*Week 1, slot A. Design it out loud, as you would on a whiteboard, then fill in the sections below. Give yourself about 45 minutes before looking at the Stripe docs. Recording a voice memo while you talk it through is worth doing too. Background: [API Design](../../HLD/Integration%20Design/API%20Design/API%20Design.md) and its [Cheat Sheet](../../HLD/Integration%20Design/API%20Design/Cheat%20Sheet.md).*

## The brief

**"Design the public REST API for a bookings platform."** Businesses such as salons, clinics and gyms list services and staff with available time slots. Partner apps call your API to book on behalf of their end users.

**Functional requirements**
- List a business's services and search available slots by date range (there could be thousands, so it needs pagination)
- Create a booking for a slot (the slot can't be double-booked)
- Get, reschedule and cancel a booking
- List a customer's bookings, filtered by status

**Constraints to design for**
- Partners are on flaky mobile networks and retry POSTs. A retry must never create two bookings, so use **idempotency keys**
- Partners integrate once and hate breaking changes, so you need **versioning**
- When something fails (slot taken, invalid time, rate limited), partners need errors they can act on, so define a **consistent error format**
- Slot lists change while partners page through them, so use **cursor pagination**, not offset

**Talk through, in this order:** core entities, then endpoints with methods and status codes, then example request and response bodies for create booking and the error format, then deep dives on each constraint.

**Stretch:** how does the partner find out the business cancelled the booking? (A preview of webhooks in week 4.)

---

## Core entities
*Business, Service, Slot, Booking, Customer: key fields and how they relate.*

*Session 1 (14 Dec): done, with hints on Staff and on Service duration.*

- **Business** has many Services and many Staff.
- **Service**: belongs to a Business. Needs a `duration` (a trim is 30 minutes, a colour is 90), so a slot's end time is `start_time + duration`.
- **Staff**: belongs to a Business. One slot is on one person's calendar.
- **Slot**: start time, status (`available` / `booked`), and the Staff member and Service it's for.
- **Booking**: points at a Slot and a Customer. Has its own status (`confirmed` / `cancelled`), because cancelled bookings still need to exist: partners can GET them, businesses can see who cancelled, and the brief asks to filter by status. Dropped `pending` because nothing needed it.
- **Customer** has many Bookings.

```mermaid
classDiagram
    Business "1" --> "*" Service
    Business "1" --> "*" Staff
    Service "1" --> "*" Slot
    Staff "1" --> "*" Slot
    Slot "1" --> "0..1" Booking
    Customer "1" --> "*" Booking

    class Business {
        id
    }
    class Service {
        id
        business_id
        duration
    }
    class Staff {
        id
        business_id
    }
    class Slot {
        id
        service_id
        staff_id
        start_time
        status: available | booked
    }
    class Booking {
        id
        slot_id
        customer_id
        status: confirmed | cancelled
    }
    class Customer {
        id
    }
```


## Endpoints

*Sessions 1 and 2: all done.*

| Method | Path | Purpose | Status codes |
| ------ | ---- | ------- | ------------ |
| GET | `/v1/businesses/{id}/services` | List a business's services | 200, 404 if the business doesn't exist |
| GET | `/v1/businesses/{id}/services/{id}/slots?status=available&startDate=2026-12-14&endDate=2026-12-16&staff_id=123&limit=20&cursor=...` | Search available slots for a service. `staff_id` is optional: leave it out for "any stylist" | 200, 404 |
| POST | `/v1/bookings` (header `Idempotency-Key`) | Create a booking for a slot | 201 created, 409 slot already taken, 404 or 422 slot doesn't exist, 422 key reused with a different body |
| GET | `/v1/bookings/{id}` | Get a booking | 200, 404 (also when it belongs to another partner), 400 malformed ID |
| POST | `/v1/bookings/{id}/reschedule` | Move a booking to a new slot. Body: `{"new_slot_id": "slot_900"}` | 200 with the updated booking, 409 new slot taken (booking unchanged), 404 |
| POST | `/v1/bookings/{id}/cancel` | Cancel a booking. Optional body: `{"reason": "..."}` | 200 with the cancelled booking, 409 already cancelled, 422 cancellation window closed, 404 |
| GET | `/v1/customers/{id}/bookings?status=confirmed&limit=20&cursor=...` | List a customer's bookings, filtered by status | 200, 404 |

**Defending the choices (session 2):**
- **Another partner's booking → 404, not 403.** A 403 confirms the ID exists. My answer.
- **Cancel isn't `DELETE`:** the booking has to stay with `status: cancelled`. My answer. **Not a `PATCH` of status either** (needed help): a generic PATCH lets partners make any status change (e.g. revive a cancelled booking), and cancelling has side effects (free the slot, check the cancellation window, fire a webhook). It's a state transition, so model it as an action: `POST /bookings/{id}/cancel`. It also gets idempotency keys for free.
- **Reschedule follows the same pattern** (my answer). Book the new slot before releasing the old one (my answer), all in one transaction: conditional update on the new slot, free the old one, repoint the booking. If the new slot is taken, return 409 and leave the booking on the old slot.
- **List by customer:** the partner's API key identifies the partner, not the customer, so the customer ID has to be passed. Put it in the path so it's required. With user-delegated OAuth (week 3) the token could carry it. The path doesn't secure it: the server must still only return the calling partner's bookings.
- **Cursor, not offset, here too.** I argued offset is enough because only the customer changes their own bookings. Counter: the salon can cancel too, so with `status=confirmed` items drop out mid-paging, and partners want one pagination style across the API.
| | | | |
| | | | |
| | | | |
| | | | |

## Example: create booking

*Session 2 (17 Dec).*

**Request**
```http
POST /v1/bookings
Idempotency-Key: 3f9a1c2e-...

{
  "slot_id": "slot_812",
  "customer_id": "cus_123"
}
```
Only the two IDs: the server gets the service, staff and business from the slot. Don't make the partner send IDs the server can work out, or you have to handle them not matching.

**Response**
```http
201 Created
Location: /v1/bookings/bk_123

{
  "id": "bk_123",
  "slot_id": "slot_812",
  "customer_id": "cus_123",
  "status": "confirmed"
}
```

## Error format
*One shape for every error. Show an example for "slot already taken".*

*Session 2: I had `error`, `code` and `message`. Added `param` and `request_id` with a hint.*

409 Conflict:
```json
{
  "error": {
    "code": "slot_unavailable",
    "message": "Slot slot_812 has already been booked.",
    "param": "slot_id",
    "request_id": "req_7Hk2..."
  }
}
```
- `code`: machine-readable, so partner code can branch on it.
- `message`: what to show or log.
- `param`: which field caused it.
- `request_id`: for support and logs (also a `Request-Id` header on every response). Optional `doc_url`.
- The point to say out loud: every error from every endpoint has this same shape.

## Deep dives

### Double booking (concurrency)
*Session 2: needed the answer, then said it back.*

Two different partners book the same slot at the same moment. If "check it's available" and "mark it booked" are separate steps, both can see `available` and both book it. Fix: do the check and the update in one database statement, so nothing can get in between.

```sql
UPDATE slots SET status = 'booked'
WHERE id = 'slot_812' AND status = 'available';
```
1 row updated: you won, create the booking, return 201. 0 rows: someone beat you, return 409. Called a conditional update, or optimistic locking.

### Idempotency keys
*Session 2: the core of this was my own answer.*

The partner's POST times out (the response is lost, but the booking was made), so it retries. Without idempotency the retry gets a 409 for the user's own booking, and the app thinks it failed.

Fix: the partner sends an idempotency key (a UUID per user action) and reuses it on every retry. The server stores the key with the result. If a request comes in with a key it has already seen, it returns the original 201 and the same booking, so the app gets the booking ID it never received.
- Goes in a header, `Idempotency-Key`, not the body: it's about the request, not the booking, and one piece of middleware can handle it for every POST.
- Same key with a different body is a partner bug: reject it with a 422. Store a hash of the body with the key to detect this.
- Keys expire, e.g. after 24 hours.
- Don't mix this up with concurrency: idempotency is one partner sending the same request twice, and concurrency is two partners sending different requests for the same slot.

### Versioning
*Session 2: got the version bump and additive vs breaking myself. Deprecation was new.*

Renaming `start_time` to `starts_at` is breaking, so ship `/v2` and keep `/v1` running.
- **Safe in v1:** a new field in a response, a new optional param, a new endpoint (e.g. adding `price`).
- **Needs v2:** removing or renaming a field, a new required param, changing a field's type or meaning.
- Tell partners to ignore unknown fields and handle unknown enum values, because a new status like `no_show` can break a strict `switch`.

**Getting partners off v1:** announce a sunset date (6 to 12 months) with a migration guide, add `Deprecation` and `Sunset` headers on v1 responses, track which API keys still call v1, contact the stragglers directly, and switch it off when usage is close to zero.

Stripe's alternative: date-based versions pinned per account (`Stripe-Version: 2024-06-20`).

### Cursor pagination
*Session 1: done, with help on the tie-breaker and the response fields.*

**Why not offset:** slots change while the partner pages through them.
- New items added ahead of you push everything along, so you see some of them twice on the next page.
- The more likely case here: we filter on `status=available`, so when slots on earlier pages get booked they drop out of the results, everything shifts back, and the next page silently skips slots that were actually free.

**How a cursor fixes it:** each response gives a reference to the last item you saw, and the next call asks for the next N after that item. What was added or removed earlier doesn't matter.

**Sort order:** `start_time`, then `id` as a tie-breaker (three stylists can all have a 10:00 slot). Sorting by `id` alone is unique but not in time order. The cursor holds the last `(start_time, id)` pair, encoded as an opaque string so partners can't depend on what's inside.

**Response:**
```json
{
  "data": [
    { "id": "slot_812", "service_id": "svc_123", "staff_id": "staff_123",
      "start_time": "2026-12-15T10:00:00Z", "end_time": "2026-12-15T10:30:00Z",
      "status": "available" }
  ],
  "next_cursor": "eyJ0IjoiMjAyNi0xMi0xNVQxMDowMCIsImlkIjo4MTV9",
  "has_more": true
}
```
- `next_cursor`: send back as `?cursor=...` for the next page.
- `has_more: false` (and `next_cursor: null`) means the last page.
- `limit` param with a default (20) and a max (100).

### Error handling
*Session 2.* Status codes so far: 201, 409 slot taken, 404 or 422 bad `slot_id` (404 usually means the URL's resource is missing, so 422 fits an ID in the body better), 422 reused key, 429 rate limited with a `Retry-After` header. All use the error shape above.

## Stretch: notifying partners of cancellations
*Session 2: I said it's an event, so push it with a message queue or websocket. Sharpened with a hint.*

Partners are external companies, so they can't read our internal queue, and a websocket open from every partner server is awkward. Standard answer: **webhooks**. The partner registers a URL, and when the salon cancels, we POST a `booking.cancelled` event to it, signed so they can verify it's from us, and retried if their server is down. An internal queue sits behind the webhooks and drives the deliveries and retries. (Week 4 covers this in depth.)


---

## What I missed vs Stripe
*Compare after you've finished, then note the gaps here. This is the part to revise from later.*

**Where I needed a nudge (session 1):**
- Missed Staff as an entity. Trick: pull the nouns out of the brief.
- Thought Booking didn't need a status. The "filter by status" requirement and cancel both need it.
- Service `duration`, which the slot's end time depends on.
- Search path: started unscoped (`/v1/slots`), and `date>startDate` isn't valid query syntax. Use `key=value` params and ISO 8601 dates.
- Putting staff in the path forces one call per stylist. Make it an optional query filter instead.
- Cursor sort order needs a unique tie-breaker: `start_time`, then `id`.
- The pagination fields: `next_cursor` and `has_more`.

**Where I needed a nudge (session 2):**
- The 409 Conflict for "slot already taken".
- Preventing double booking: put the check and the update in one statement (conditional update). I first confused this with idempotency.
- Same idempotency key with a different body: reject it.
- Error fields `param` and `request_id`.
- Deprecating an old version.
- Cancellation notifications: webhooks, not an internal queue or websockets.
- Cancel as an action (`POST .../cancel`) rather than a PATCH of status.
- List by customer: the API key identifies the partner, not the customer.
- Offset vs cursor for the customer's bookings: the salon can change bookings too.
- Still open: is the two-level slots path too deep (the cheat sheet says one level)?


- [Pagination](https://docs.stripe.com/api/pagination):
  - Two cursor params, `starting_after` and `ending_before`, so the caller can page forwards or backwards. I only had forwards.
  - Same as mine: `has_more` in the response and a `limit` param (a query param on a GET, not a body).
  - Auto-pagination is a feature of Stripe's client libraries (the SDK loops through the pages for you), not of the API itself. Worth mentioning: good SDKs hide pagination from partners.
  - The Search API paginates differently: an opaque `page` token and `next_page` in the response, instead of an object ID. Search results aren't sorted by ID, so "after this ID" doesn't work there. That's the same reason I used an opaque cursor over `(start_time, id)` for slots. (A Stripe-style `starting_after=slot_815` could also work if the server looks up that slot's `start_time`, but it breaks if that slot has been deleted. An opaque token carries the values itself.)
- [Errors](https://docs.stripe.com/api/errors):
  - Same as mine: standard HTTP status codes, plus `code`, `message` and `param` in an `error` object.
  - Gap: Stripe has a `type` field, a broad group (`api_error`, `card_error`, `idempotency_error`, `invalid_request_error`). The partner branches on `type` first to decide what to do (retry, show the user, or fix their own code), then on `code` for detail. Mine only had `code`.
  - Extra fields only appear when relevant, e.g. `decline_code` for card errors. For bookings, a `slot_unavailable` error could carry something domain-specific in the same way.
  - My "key reused with a different body" case has its own type there: `idempotency_error`.
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests):
  - Matches my design: key in an `Idempotency-Key` header (a V4 UUID is suggested), same result returned on a retry, an error if the parameters differ, keys removed after 24 hours.
  - Only POSTs need a key. GET and DELETE are idempotent already.
  - Detail I didn't cover: a result is only saved once the endpoint actually starts running. If the request failed validation, nothing is saved, so the partner can fix it and retry with the same key.
  - Detail I didn't cover: two requests with the same key arriving at the same time. The second gets an error instead of running twice.
- [Versioning](https://docs.stripe.com/api/versioning):
  - Different approach: date-named versions instead of v1, v2. Each account is pinned to the version it started on, and can override it per request with the `Stripe-Version` header. Partners upgrade when they choose.
  - Fixed release cadence: non-breaking changes monthly, breaking changes in a couple of bigger releases a year.
  - The URL still says `/v1` and has never changed. Stripe makes lots of small breaking changes, so a new URL version for each one wouldn't scale. Instead, it keeps translation layers between the dated versions.
  - Trade-off for an interview: URL versions (`/v2`) are simple and fine for rare, big changes. Date-pinned versions suit an API that changes often, but cost more to maintain.
