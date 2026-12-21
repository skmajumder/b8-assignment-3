# EventHive Event Booking Database

## Project Overview

EventHive is a PostgreSQL database design for an event booking system. It stores user accounts, events, and ticket bookings. The database supports reports for booking history, events without bookings, available technology events, and ticket sales and revenue.

## Design Overview

The database has three tables: `users`, `events`, and `bookings`.

- User email addresses are unique. User roles are `attendee` or `organizer`, with `attendee` as the default.
- Each event belongs to one organizer. Event titles are not unique, so separate events may share a title.
- Each booking belongs to one user and one event. A user may book the same event more than once.
- Booking status is `confirmed` or `cancelled`, with `confirmed` as the default. Cancelled bookings remain in booking history but are excluded from ticket sales and revenue.
- A booking stores its total price at booking time, so a later event price change does not alter the booking total.
- Events have a positive seat capacity. Available seats remain between zero and capacity, and a new event starts with all seats available.
- All tables include automatically populated `created_at` and `updated_at` timestamps. `updated_at` is refreshed when a row changes.
- Confirmed bookings reserve seats. Cancellation restores the seats while preserving the booking record. A booking is rejected if there are not enough seats.
- Organizers may book events run by other users, but may not book their own events.

## Database Tables

### `users`

Stores attendee and organizer accounts. Each user has an automatically generated `id`, name, unique email address, and hashed password. The `role` field is restricted to `attendee` or `organizer` and defaults to `attendee`. Both timestamp fields are populated automatically.

### `events`

Stores each event's title, description, category, date and time, location, seat capacity, availability, and ticket price. `organizer_id` references `users.id`, linking every event to its organizer. Capacity must be positive, available seats must stay between zero and capacity, and price may be zero but cannot be negative. Event titles are not unique, so different events can share a title.

### `bookings`

Stores each booking's event, user, ticket quantity, total price, status, and timestamps. `attendee_id` references `users.id`, and `event_id` references `events.id`. A booking must contain at least one ticket and starts as `confirmed`; it may later be `cancelled`. Repeat bookings by the same user for the same event are allowed. The stored total preserves the price paid when the booking was made.

## Table Relationships

| Relationship | Cardinality | Meaning |
| --- | --- | --- |
| User organizes events | User 1:N Events; Event N:1 User | A user can organize zero or more events; each event has one organizer. |
| User makes bookings | User 1:N Bookings; Booking N:1 User | A user can make zero or more bookings; each booking belongs to one user. |
| Event receives bookings | Event 1:N Bookings; Booking N:1 Event | An event can receive zero or more bookings; each booking is for one event. |

Attendance is many-to-many: a user can attend many events, and an event can have many attendees. The `bookings` table represents this relationship through the last two relationships above. The organizer relationship is separate.

## ERD

[View the EventHive ERD](https://drawsql.app/teams/shuvo-workspace/diagrams/eventhive-erd-2)

## SQL Queries

The four PostgreSQL queries are in [`queries.sql`](queries.sql), in assignment order:

1. **Booking history:** joins bookings to users and events, includes cancelled bookings, and sorts by booking ID.
2. **Events with no booking history:** uses `NOT EXISTS`; events with only cancelled bookings still count as having booking history.
3. **Available tech events:** filters for tech events with seats available on or after the fixed Dhaka time cutoff, then sorts by event date and ID.
4. **Ticket sales and revenue:** groups confirmed bookings by event, includes events with more than two confirmed bookings, and sorts by revenue then event ID.

The query output aliases and sort rules match the assignment requirements. Sample data and expected outputs are available in the assignment’s [QUERY.md](https://github.com/Apollo-Level2-Web-Dev/B8A3/blob/main/QUERY.md).

## Viva Video

[View the Viva questions](https://drive.google.com/drive/folders/1dgwiFsrYIPAH7HXD1tYYtba_-dPhlFVt?usp=drive_link)