# EventHive

EventHive is a PostgreSQL database for an event booking platform. Organizers publish events, users book tickets, and the reports show booking history, events nobody has booked, available tech events, and revenue per event.

## Files

- `schema.sql`: creates the three tables, their constraints and the `updated_at` triggers
- `queries.sql`: the four report queries

## Tables

**users** stores every account. `email` is unique, `password` holds a hash, and `role` is either `attendee` (default) or `organizer`.

**events** stores the events and who runs them. `total_seats` must be positive, `available_seats` must be between 0 and `total_seats`, and `price` cannot be negative. Titles are not unique, so events are always identified by `id`.

**bookings** connects a user to an event. It stores the number of tickets, the total price and a status of `confirmed` (default) or `cancelled`.

All tables have an auto-generated `id` primary key and `created_at` / `updated_at` timestamps.

## Relationships

| Relationship | Forward | Reverse | Foreign key |
|---|:---:|:---:|---|
| User organizes events | 1:N | N:1 | `events.organizer_id` → `users.id` |
| User makes bookings | 1:N | N:1 | `bookings.attendee_id` → `users.id` |
| Event receives bookings | 1:N | N:1 | `bookings.event_id` → `events.id` |

Users and events also have a many-to-many attendance relationship, which goes through `bookings`. The same user can book the same event more than once, so there is no unique constraint on that pair.

## Design notes

- `total_price` is saved on the booking. If the event price changes later, old bookings keep the amount that was charged.
- Cancelled bookings are kept as history but are left out of ticket sales and revenue.
- The schema does not automate every rule. Setting the starting seat count, changing `available_seats` on booking or cancellation, and stopping organizers from booking their own events must be handled by the code that creates or cancels a booking.

## Queries

1. **Booking history**: joins `bookings` with `users` and `events` using `INNER JOIN`.
2. **Events with no booking history**: uses `NOT EXISTS`, so an event with only cancelled bookings is not listed.
3. **Available tech events**: filters by category, free seats and a start time on or after 1 February 2027, 09:00 in Dhaka.
4. **Ticket sales and revenue**: `WHERE` keeps confirmed bookings, then `HAVING` keeps events with more than two of them. Grouping by event ID keeps events with the same title separate.

## Links

- ERD: https://drive.google.com/file/d/1dxysNVTNNQYsgVumTB4BeysVvQ_ACIhs/view?usp=sharing
- Viva video: ADD_VIDEO_LINK
