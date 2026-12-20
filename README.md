# EventHive — Database Design & SQL Queries

## Project Overview

EventHive is an Event and Ticket Booking Platform.

This Assignment-3 focuses on designing a PostgreSQL database and writing SQL queries to manage and analyze booking information.

The database has three tables:

- `users`
- `events`
- `bookings`

## Design Considerations

- Used Primary Keys and Foreign Keys.
- Applied constraints to maintain data accuracy.
- Used `NUMERIC(10,2)` for prices.
- Kept original booking prices.
- Kept cancelled bookings in booking history.
- Used timestamps to track record creation and updates.

## Database Tables

### 1. Users
Stores user information.

- `id`, `name`, `email`, `password`, `role`
- `created_at`, `updated_at`

### 2. Events
Stores event information.

- `id`, `title`, `description`, `category`, `date`, `location`
- `total_seats`, `available_seats`, `price`, `organizer_id`
- `created_at`, `updated_at`

### 3. Bookings
Stores ticket booking information.

- `id`, `event_id`, `attendee_id`, `tickets_booked`
- `total_price`, `status`
- `created_at`, `updated_at`

## Table Relationships

- **Users → Events (1:N):** One organizer can create multiple events.
- **Users → Bookings (1:N):** One user can make multiple bookings.
- **Events → Bookings (1:N):** One event can have multiple bookings.
- **Users ↔ Events (M:N):** Users can book multiple events through the `bookings` table.

## ERD

ERD link: https://drawsql.app/teams/md-jahirul-workspace/diagrams/eventhive

## SQL Queries Explanation

- **Query 1:** Shows all booking information using `INNER JOIN`.
- **Query 2:** Finds events with no booking history using `NOT EXISTS`.
- **Query 3:** Finds available tech events using `WHERE` and `ORDER BY`.
- **Query 4:** Calculates confirmed bookings, tickets sold, and revenue using `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.

## Viva Video

Video link: https://drive.google.com/drive/folders/1b22ui3KnEaqwCNftphVqYgJOk0O6Cx_n?usp=sharing

## Conclusion

This project helped me learn database design, table relationships, constraints, and PostgreSQL queries.