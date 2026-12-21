# EventHive — Database Design & SQL Queries

**Batch 8 · Assignment 3 (B8A3) · PostgreSQL**

## Project Overview

EventHive is a PostgreSQL database design for an event management and ticket booking platform.
It models **users** (attendees and organizers), **events**, and **bookings**, supporting key operational reports such as full booking history, never-booked events, upcoming available tech events, and revenue summaries from confirmed bookings.

This project demonstrates relational schema design (primary keys, foreign keys, cardinality, and integrity constraints) along with four core PostgreSQL queries using `INNER JOIN`, `NOT EXISTS`, `WHERE` / `AND` / `ORDER BY`, and `GROUP BY` / `HAVING` / `COUNT` / `SUM`.

---

## Design Considerations

- **Three normalized tables:** `users`, `events`, and `bookings`.
- **Flexible validation with `CHECK` constraints:** `role` (`'attendee'`, `'organizer'`) and `status` (`'confirmed'`, `'cancelled'`) use `CHECK` constraints instead of PostgreSQL `ENUM` types so allowed values are easy to evolve.
- **Exact monetary storage:** Ticket `price` and booking `total_price` use `NUMERIC(10,2)` (never floating-point) to store BDT amounts accurately to two decimal places.
- **Timezone-safe timestamps:** Event `date`, `created_at`, and `updated_at` use `TIMESTAMPTZ` so comparisons against fixed cutoffs (such as `2027-02-01 09:00:00+06`, Asia/Dhaka) remain accurate regardless of the session timezone.
- **Automatic timestamps:** Every table includes `created_at` and `updated_at` defaulting to `NOW()`, with a `BEFORE UPDATE` trigger refreshing `updated_at` whenever a row changes.
- **Password security:** Passwords are always stored as hashed strings, never plain text.
- **Price snapshot rule:** `bookings.total_price` records `tickets_booked * events.price` at the time of booking. Later changes to `events.price` leave earlier booking totals unchanged.
- **Seat inventory rules:**
  - `total_seats` must be positive (`> 0`).
  - Events start with `available_seats = total_seats`.
  - `available_seats` stays within `0` and `total_seats` inclusive.
  - A confirmed booking reduces `available_seats` by `tickets_booked` (rejected if insufficient seats remain).
  - Cancelling a booking restores its seats while keeping the row in booking history; cancelled rows are excluded from ticket sales and revenue.
- **Non-unique event titles:** Different events can share the same `title` (e.g., two `SQL Bootcamp` events in Dhaka and Chattogram), so queries group by `e.id, e.title` rather than `title` alone.
- **Organizer self-booking restriction:** Both `attendee` and `organizer` roles can book tickets, but an organizer can only book events organized by someone else (`events.organizer_id <> bookings.attendee_id`).
- **History preservation:** Foreign keys use `ON DELETE RESTRICT` so referenced users or events cannot be deleted while booking or event history exists.

---

## Database Tables

### `users`

Stores all EventHive accounts (`attendee` and `organizer`).

| Column | PostgreSQL Type | Constraints & Defaults |
| :--- | :--- | :--- |
| `id` | `INT GENERATED ALWAYS AS IDENTITY` | `PRIMARY KEY`, `NOT NULL` |
| `name` | `VARCHAR(100)` | `NOT NULL` |
| `email` | `VARCHAR(255)` | `NOT NULL`, `UNIQUE` |
| `password` | `VARCHAR(255)` | `NOT NULL` (stored hashed) |
| `role` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'attendee'`, `CHECK (role IN ('attendee', 'organizer'))` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` (auto-refreshed on update) |

### `events`

Stores events created by organizers. Different events may share the same `title`.

| Column | PostgreSQL Type | Constraints & Defaults |
| :--- | :--- | :--- |
| `id` | `INT GENERATED ALWAYS AS IDENTITY` | `PRIMARY KEY`, `NOT NULL` |
| `title` | `VARCHAR(200)` | `NOT NULL` (non-unique) |
| `description` | `TEXT` | `NOT NULL` |
| `category` | `VARCHAR(50)` | `NOT NULL` |
| `date` | `TIMESTAMPTZ` | `NOT NULL` |
| `location` | `VARCHAR(200)` | `NOT NULL` |
| `total_seats` | `INT` | `NOT NULL`, `CHECK (total_seats > 0)` |
| `available_seats` | `INT` | `NOT NULL`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)` |
| `price` | `NUMERIC(10,2)` | `NOT NULL`, `CHECK (price >= 0)` |
| `organizer_id` | `INT` | `NOT NULL`, `FOREIGN KEY REFERENCES users(id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` (auto-refreshed on update) |

### `bookings`

Stores ticket bookings linking users to events. A user can book the same event multiple times.

| Column | PostgreSQL Type | Constraints & Defaults |
| :--- | :--- | :--- |
| `id` | `INT GENERATED ALWAYS AS IDENTITY` | `PRIMARY KEY`, `NOT NULL` |
| `event_id` | `INT` | `NOT NULL`, `FOREIGN KEY REFERENCES events(id) ON DELETE RESTRICT` |
| `attendee_id` | `INT` | `NOT NULL`, `FOREIGN KEY REFERENCES users(id) ON DELETE RESTRICT` |
| `tickets_booked` | `INT` | `NOT NULL`, `CHECK (tickets_booked >= 1)` |
| `total_price` | `NUMERIC(10,2)` | `NOT NULL`, `CHECK (total_price >= 0)` (price snapshot at booking time) |
| `status` | `VARCHAR(20)` | `NOT NULL`, `DEFAULT 'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT NOW()` (auto-refreshed on update) |

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| :--- | :---: | :---: | :--- |
| `users` organizes `events` | 1:N | N:1 | An organizer can run zero or more events. Each event belongs to exactly one organizer (`events.organizer_id`). |
| `users` makes `bookings` | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to exactly one user (`bookings.attendee_id`). |
| `events` receives `bookings` | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for exactly one event (`bookings.event_id`). |
| `users` attends `events` | M:N | M:N | A user can attend many events, and an event can have many attendees. Modeled through `bookings` using the two relationships above (separate from the organizer relationship). |

---

## ERD

[EventHive ERD (Lucidchart)](https://lucid.app/lucidchart/3fb25906-496b-44f4-a9d2-def173aaa1a2/view?page=0_0)

---

## `queries.sql` Explanation

All four PostgreSQL queries are stored in [queries.sql](queries.sql), in order, labeled `-- Query 1` through `-- Query 4`. Sample DDL and `INSERT` statements are intentionally excluded so the file contains only the four submission queries.

### Query 1: Booking history (`INNER JOIN`)
Returns every booking (including `cancelled` rows) with the attendee's name and event details, sorted by `booking_id` ascending. Joins `bookings` to `users` (`b.attendee_id = u.id`) and `events` (`b.event_id = e.id`) with `INNER JOIN`; because both foreign keys are `NOT NULL`, every booking row matches cleanly.

- **Columns:** `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`

### Query 2: Events with no booking history (`NOT EXISTS`)
Finds events that have never received any booking row. The correlated `NOT EXISTS` subquery checks whether *any* row in `bookings` references `e.id` regardless of `status`, so events with only cancelled bookings (such as event `106`) are still treated as having booking history.

- **Columns:** `event_id`, `title`, `category`

### Query 3: Available tech events (`WHERE`, `AND`, `ORDER BY`)
Lists `tech` events with `available_seats > 0` starting on or after `TIMESTAMPTZ '2027-02-01 09:00:00+06'` (Dhaka time, inclusive). Using an explicit `TIMESTAMPTZ` literal keeps results consistent across server/session timezones. Sorted by `e.date ASC, e.id ASC`.

- **Columns:** `event_id`, `title`, `available_seats`, `price`

### Query 4: Ticket sales and revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)
Reports only events with strictly more than two confirmed bookings. `WHERE b.status = 'confirmed'` filters out cancelled bookings **before** grouping. `GROUP BY e.id, e.title` keeps separate events with the same title distinct. `HAVING COUNT(b.id) > 2` removes events with two or fewer confirmed bookings **after** aggregation. Results are ordered by `revenue DESC, e.id ASC`.

- **Columns:** `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`

---

## Key Features

- Normalized three-table PostgreSQL design (`users`, `events`, `bookings`) with full PK/FK integrity
- Explicit `CHECK`, `UNIQUE`, `NOT NULL`, and `DEFAULT` constraints plus business-rule enforcement
- Exact `NUMERIC(10,2)` pricing with booking-time price snapshots
- Timezone-independent `TIMESTAMPTZ` cutoff filtering
- All four queries verified against PostgreSQL 19.0 using the B8A3 sample dataset (5 users, 7 events, 15 bookings)

---

## Viva Video

[EventHive Viva Video (Google Drive)](https://drive.google.com/file/d/1ERKYhRAvR-3A566dBYITS9m8h8mI0-gy/view)

---

## Conclusion

EventHive demonstrates how relational modeling, constraints, and core PostgreSQL querying (`INNER JOIN`, `NOT EXISTS`, filtering, grouping, and aggregation) work together to keep ticket inventory accurate and produce reliable event revenue reports.
