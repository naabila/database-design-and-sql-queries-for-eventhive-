# EventHive — Database Design & SQL Queries

**Batch:** 8  
**Assignment:** 3  
**Database:** PostgreSQL

## Project Overview

EventHive is an event management and ticket booking database system. It manages users, events, and ticket bookings.

The database supports two types of users: attendees and organizers. Users can book tickets for events, while organizers can create and manage their own events.

The purpose of this assignment is to design a relational database, establish relationships between tables, enforce data integrity, and retrieve useful information using SQL queries.

## Database Tables

The database consists of three main tables:

### 1. Users

Stores information about registered users.

| Column | Description |
|---|---|
| id | Primary key |
| name | User's full name |
| email | Unique email address |
| password | Hashed password |
| role | User role: `attendee` or `organizer` |
| created_at | Record creation timestamp |
| updated_at | Last update timestamp |

**Constraints:**
- `id` is the primary key.
- `email` must be unique.
- `name`, `email`, `password`, and `role` are required.
- The default role is `attendee`.
- Role must be either `attendee` or `organizer`.

### 2. Events

Stores information about events created by organizers.

| Column | Description |
|---|---|
| id | Primary key |
| title | Event title |
| description | Event description |
| category | Event category |
| date | Event date and time |
| location | Event location |
| total_seats | Total event capacity |
| available_seats | Currently available seats |
| price | Price per ticket |
| organizer_id | Foreign key referencing users |
| created_at | Record creation timestamp |
| updated_at | Last update timestamp |

**Constraints:**
- `id` is the primary key.
- `organizer_id` references `users(id)`.
- `total_seats` must be greater than zero.
- `available_seats` must be between zero and `total_seats`.
- `price` cannot be negative.
- All required fields must contain values.
- Event titles do not need to be unique.

### 3. Bookings

Stores ticket booking information.

| Column | Description |
|---|---|
| id | Primary key |
| event_id | Foreign key referencing events |
| attendee_id | Foreign key referencing users |
| tickets_booked | Number of tickets booked |
| total_price | Total booking price |
| status | Booking status |
| created_at | Record creation timestamp |
| updated_at | Last update timestamp |

**Constraints:**
- `id` is the primary key.
- `event_id` references `events(id)`.
- `attendee_id` references `users(id)`.
- At least one ticket must be booked.
- `total_price` cannot be negative.
- The default booking status is `confirmed`.
- Status must be either `confirmed` or `cancelled`.
- A user can make multiple bookings for the same event.

## Entity Relationships

The database contains the following relationships:

1. **Users → Events (One-to-Many)**  
   One organizer can create multiple events, but each event belongs to one organizer.

2. **Users → Bookings (One-to-Many)**  
   One user can make multiple bookings, but each booking belongs to one user.

3. **Events → Bookings (One-to-Many)**  
   One event can have multiple bookings, but each booking belongs to one event.

4. **Users ↔ Events (Many-to-Many)**  
   Users can book multiple events, and an event can be booked by multiple users. The `bookings` table resolves this many-to-many relationship.

## Business Rules

The database design must support the following business rules:

- Both attendees and organizers can book tickets.
- Organizers cannot book their own events.
- Each event must belong to an organizer.
- A new event starts with all seats available.
- A booking requires at least one ticket.
- A booking cannot exceed the event's available seats.
- A new booking has `confirmed` status.
- Confirmed bookings reduce available seats.
- Cancelling a confirmed booking restores the reserved seats.
- Cancelled bookings remain in the database to preserve booking history.
- Cancelled bookings are excluded from ticket sales and revenue calculations.
- The booking's `total_price` is calculated using the ticket price at booking time.
- Changing an event's ticket price must not change previous booking totals.
- Duplicate event titles are allowed.

## SQL Queries

The assignment includes four SQL queries.

### Query 1: Booking History

Retrieves booking history with attendee and event information.

**Techniques used:**
- `INNER JOIN`
- `ORDER BY`

The result includes confirmed and cancelled bookings.

### Query 2: Events With No Booking History

Finds events that have never received a booking.

**Techniques used:**
- `NOT EXISTS`
- Subquery
- `ORDER BY`

An event with only cancelled bookings is not considered an event without booking history.

### Query 3: Available Technology Events

Retrieves technology events that:
- Have available seats.
- Belong to the `tech` category.
- Have an event date on or after February 1, 2027, at 09:00 (+06:00).

**Techniques used:**
- `WHERE`
- `AND`
- `ORDER BY`

### Query 4: Ticket Sales and Revenue

Calculates confirmed bookings, tickets sold, and revenue for events with more than two confirmed bookings.

**Techniques used:**
- `INNER JOIN`
- `WHERE`
- `GROUP BY`
- `HAVING`
- `COUNT()`
- `SUM()`
- `ORDER BY`

Cancelled bookings are excluded from the calculation. Events are ordered by revenue in descending order. If revenues are equal, the smaller event ID appears first.

## Sample Data

The database includes sample records for:
- 2 organizers
- 2 attendees
- 5 events
- 10 bookings

The sample data demonstrates:
- Events with no booking history.
- Events with cancelled bookings.
- Events with multiple confirmed bookings.
- Duplicate event titles.
- Different event categories.

## How to Run the Project

1. Open PostgreSQL using pgAdmin, DBeaver, or another PostgreSQL client.
2. Create a new database named `eventhive`.
3. Connect to the newly created database.
4. Execute the table creation SQL.
5. Insert the sample users, events, and bookings.
6. Execute the four assignment queries.
7. Check the query results against the expected requirements.

## Expected Query Results

| Query | Expected Result |
|---|---|
| Query 1 | 10 booking records |
| Query 2 | Event ID 2 |
| Query 3 | Events 1, 2, 4, and 5 |
| Query 4 | Events 1, 5, and 4, ordered by revenue |

### Query 4 Expected Revenue

| Event ID | Confirmed Bookings | Tickets Sold | Revenue |
|---|---:|---:|---:|
| 1 | 3 | 6 | 600.00 |
| 5 | 3 | 4 | 480.00 |
| 4 | 3 | 4 | 300.00 |

## Additional Implementation Requirements

The complete assignment also requires database-level automation for:

- Automatically setting `created_at` and refreshing `updated_at`.
- Initializing available seats when an event is created.
- Validating available seats before confirming a booking.
- Automatically calculating the booking total price.
- Reducing available seats after a confirmed booking.
- Restoring seats after cancellation.
- Preventing organizers from booking their own events.

These behaviors should be implemented using PostgreSQL triggers and functions where appropriate.

## Conclusion

This project demonstrates relational database design, primary and foreign keys, constraints, one-to-many and many-to-many relationships, subqueries, joins, aggregation, and filtering in PostgreSQL.

The database structure provides the foundation for an event management and ticket booking system.