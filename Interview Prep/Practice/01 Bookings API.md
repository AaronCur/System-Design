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

*Session 1: first two rows done. Pick up from "create a booking".*

| Method | Path | Purpose | Status codes |
| ------ | ---- | ------- | ------------ |
| GET | `/v1/businesses/{id}/services` | List a business's services | 200, 404 if the business doesn't exist |
| GET | `/v1/businesses/{id}/services/{id}/slots?status=available&startDate=2026-12-14&endDate=2026-12-16&staff_id=123&limit=20&cursor=...` | Search available slots for a service. `staff_id` is optional: leave it out for "any stylist" | 200, 404 |
| | | | |
| | | | |
| | | | |
| | | | |

## Example: create booking

**Request**
```http

```

**Response**
```http

```

## Error format
*One shape for every error. Show an example for "slot already taken".*

```json

```

## Deep dives

### Idempotency keys


### Versioning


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


## Stretch: notifying partners of cancellations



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


- [Pagination](https://docs.stripe.com/api/pagination):
- [Errors](https://docs.stripe.com/api/errors):
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests):
- [Versioning](https://docs.stripe.com/api/versioning):
