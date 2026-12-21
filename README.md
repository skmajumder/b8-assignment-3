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

Stores attendee and organizer accounts.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (required, unique)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at` (automatically populated timestamps)

### `events`

Stores event details, scheduling, venue, capacity, price, and organizer information.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `title` (required; not unique, so events may share a title)
- `description` (required)
- `category` (required)
- `date` (required, date and time)
- `location` (required)
- `total_seats` (required, greater than zero)
- `available_seats` (required, between zero and `total_seats`; starts equal to capacity)
- `price` (required, zero or more, stored to two decimal places)
- `organizer_id` (Foreign Key referencing `users.id`)
- `created_at`, `updated_at` (automatically populated timestamps)

### `bookings`

Stores each user's ticket booking for an event, including its quantity, price, and status.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing `events.id`)
- `attendee_id` (Foreign Key referencing `users.id`)
- `tickets_booked` (required, at least one)
- `total_price` (required, zero or more; fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at` (automatically populated timestamps)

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

[Viva video link](https://drive.google.com/drive/folders/1dgwiFsrYIPAH7HXD1tYYtba_-dPhlFVt?usp=drive_link)
