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



## Endpoints

| Method | Path | Purpose | Status codes |
| ------ | ---- | ------- | ------------ |
| | | | |
| | | | |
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


### Error handling


## Stretch: notifying partners of cancellations



---

## What I missed vs Stripe
*Compare after you've finished, then note the gaps here. This is the part to revise from later.*

- [Pagination](https://docs.stripe.com/api/pagination):
- [Errors](https://docs.stripe.com/api/errors):
- [Idempotent requests](https://docs.stripe.com/api/idempotent_requests):
- [Versioning](https://docs.stripe.com/api/versioning):
