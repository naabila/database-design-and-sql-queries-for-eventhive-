# EventHive — Event Booking Management System
## Project Overview

EventHive is a PostgreSQL database project for an event booking management system.

It stores users, events, and ticket bookings. Users can have either an attendee or organizer role. Organizers can create events, while both attendees and organizers can book events. However, an organizer cannot book an event organized by themselves.

The database helps answer practical questions such as which users booked which events, which events have never received a booking, which technology events still have available seats, and how much revenue each popular event has generated.

This project demonstrates relational database design using primary keys, foreign keys, constraints, and SQL queries involving joins, existence checks, filtering, and grouping.

---

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- One user can organize multiple events, but each event belongs to one organizer.
- Both attendees and organizers can book events, but organizers cannot book their own events.
- One user can book the same event multiple times.
- One event can have multiple bookings, and the `bookings` table resolves the many-to-many relationship between users and events.
- Event titles are not unique because different events can have the same title.
- User roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use CHECK constraints.
- A booking stores the total price at the time of booking. Later changes to an event's ticket price do not affect existing bookings.
- The number of available seats must always remain between zero and the event's total seats.
- A new event starts with all its seats available.
- A confirmed booking reduces the event's available seats. Cancelling a booking restores those seats.
- Cancelled bookings remain in the database as booking history but are excluded from ticket sales and revenue calculations.
- Passwords must be stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps.
- SQL keywords are written in UPPERCASE, and table aliases are used to keep queries readable.

---

## Database Tables

### Users Table

Stores all registered users, including attendees and event organizers.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`)
- `created_at`, `updated_at`

### Events Table

Stores information about events created by organizers.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `title` (required, not unique)
- `description` (required)
- `category` (required)
- `date` (required, date and time)
- `location` (required)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and `total_seats`)
- `price` (0 or more, two decimal places)
- `organizer_id` (Foreign Key referencing Users)
- `created_at`, `updated_at`

### Bookings Table

Stores every ticket booking made by a user for an event.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing Events)
- `attendee_id` (Foreign Key referencing Users)
- `tickets_booked` (at least 1)
- `total_price` (0 or more, fixed at booking time)
- `status` (`confirmed` or `cancelled`, default `confirmed`)
- `created_at`, `updated_at`

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| Users → Events | 1:N | N:1 | One organizer can create multiple events. Each event belongs to one organizer. |
| Users → Bookings | 1:N | N:1 | One user can make multiple bookings. Each booking belongs to one user. |
| Events → Bookings | 1:N | N:1 | One event can have multiple bookings. Each booking belongs to one event. |
| Users ↔ Events | M:N | M:N | A user can book multiple events, and an event can be booked by multiple users. The bookings table resolves this relationship and stores booking details. |

---

## ERD

[EventHive Database ERD](https://drawsql.app/teams/nabila-islam/diagrams/eventhive)

The ERD contains three tables: `users`, `events`, and `bookings`.

It shows the primary keys, foreign keys, and relationships between users, organizers, events, and bookings.

---

## queries.sql Explanation

All four required SQL queries are written in the `queries.sql` file, in order, and each query is labelled with a comment.

### Query 1: INNER JOIN — Booking History

**Requirement:**

Show every booking with the attendee's name, event details, number of tickets booked, total price, and booking status. Display the results in ascending order of booking ID.

**Explanation:**

The `bookings` table is joined with the `users` table using `attendee_id` and with the `events` table using `event_id`.

Both joins use `INNER JOIN` because every booking must belong to an existing user and event.

The query includes both confirmed and cancelled bookings because the requirement is to show the complete booking history.

`ORDER BY b.id ASC` displays bookings in ascending order of their IDs.

### Query 2: NOT EXISTS — Events with No Booking History

**Requirement:**

Find events that have never received any bookings. Display the event ID, title, and category in ascending order of event ID.

**Explanation:**

The outer query selects records from the `events` table.

For each event, the subquery checks whether any booking exists with the same `event_id`.

`NOT EXISTS` returns only events for which no matching booking record is found.

Cancelled bookings are also considered booking history. Therefore, an event with only cancelled bookings is not included in the result.

### Query 3: WHERE — Available Tech Events

**Requirement:**

Find technology events that have available seats and are scheduled on or after February 1, 2027, at 9:00 AM (+06:00 timezone).

**Explanation:**

The query uses three conditions with `WHERE` and `AND`:

- `category = 'tech'` selects only technology events.
- `available_seats > 0` ensures that the event has at least one available seat.
- `date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'` includes events scheduled at or after the specified cutoff.

`ORDER BY e.date ASC, e.id ASC` sorts the events by date first and event ID second.

### Query 4: GROUP BY and HAVING — Ticket Sales and Revenue

**Requirement:**

Find events with more than two confirmed bookings and show the number of confirmed bookings, total tickets sold, and total revenue.

Sort the results by revenue in descending order. If two events have the same revenue, sort them by event ID in ascending order.

**Explanation:**

The `bookings` table is joined with the `events` table to retrieve event information.

`WHERE b.status = 'confirmed'` excludes cancelled bookings before grouping. This ensures that cancelled bookings do not contribute to ticket sales or revenue.

`GROUP BY e.id, e.title` creates a separate group for each event. Grouping by event ID ensures that events with duplicate titles remain separate.

The aggregate functions calculate:

- `COUNT(b.id)` — the number of confirmed bookings.
- `SUM(b.tickets_booked)` — the total number of tickets sold.
- `SUM(b.total_price)` — the total revenue generated.

`HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings.

Finally, `ORDER BY revenue DESC, e.id ASC` sorts events by highest revenue first and event ID for ties.

---

## Key Features

- Three-table relational database design.
- Primary keys and foreign keys to maintain relationships.
- CHECK constraints for user roles, booking statuses, ticket prices, and seat availability.
- Unique email addresses for users.
- Event titles can be duplicated.
- Booking price is stored at booking time.
- Booking history is preserved after cancellation.
- Available seats are maintained according to booking and cancellation activity.
- Uses `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.
- SQL queries tested in PostgreSQL using sample users, events, and bookings.

---

## Viva Video

**Video Submission Link:**

[https://drive.google.com/file/d/1zKw51LhywS8swTLszdmvB7epUdbbfPXj/view?usp=sharing]

Make sure the video link is publicly accessible or available to anyone with the link.

---

## Conclusion

EventHive demonstrates how a real-world event booking system can be designed using PostgreSQL and relational database concepts.

The project connects users, events, and bookings through primary keys and foreign keys while applying constraints to maintain data consistency.

The four SQL queries demonstrate how to retrieve booking history, identify events without bookings, filter available technology events, and calculate ticket sales and revenue using aggregation.

Overall, this project provides practical experience in relational database design, SQL querying, and data management using PostgreSQL.