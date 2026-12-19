# B8A3 - EventHive - Database Design & SQL Queries

**Batch 8 - Assignment 3 - PostgreSQL**

## Overview

EventHive is a PostgreSQL database designed to manage event organizers, events, and ticket bookings.

The database supports two user roles: `attendee` and `organizer`. Organizers can create events, and both roles can book tickets for events organized by someone else.

It also maintains booking history and supports reports for bookings, available seats, ticket sales, and revenue.

## Database Tables

The database contains three tables:

### 1. Users

The `users` table stores user account information.

- `id` - Primary key
- `name` - User's name
- `email` - Unique email address
- `password` - Hashed password
- `role` - User role (`attendee` or `organizer`)
- `created_at` - Record creation timestamp
- `updated_at` - Last update timestamp

### 2. Events

The `events` table stores event information.

- `id` - Primary key
- `title` - Event title
- `description` - Event description
- `category` - Event category
- `date` - Event date and time
- `location` - Event location
- `total_seats` - Total event capacity
- `available_seats` - Remaining seats
- `price` - Ticket price
- `organizer_id` - Foreign key referencing `users.id`
- `created_at` - Record creation timestamp
- `updated_at` - Last update timestamp

Each event belongs to one organizer. Different events can have the same title.

### 3. Bookings

The `bookings` table stores ticket booking information.

- `id` - Primary key
- `event_id` - Foreign key referencing `events.id`
- `attendee_id` - Foreign key referencing `users.id`
- `tickets_booked` - Number of tickets booked
- `total_price` - Total booking amount
- `status` - Booking status (`confirmed` or `cancelled`)
- `created_at` - Record creation timestamp
- `updated_at` - Last update timestamp

A user can book the same event more than once. Cancelled bookings remain in the booking history, but they are excluded from ticket sales and revenue calculations.

## Table Relationships

The database contains three relationships:

1. **Users to Events (1:N):** One organizer can organize zero or more events. Each event belongs to one organizer.
2. **Users to Bookings (1:N):** One user can make zero or more bookings. Each booking belongs to one user.
3. **Events to Bookings (1:N):** One event can receive zero or more bookings. Each booking belongs to one event.

**Many-to-Many Relationship:** Users and events have a many-to-many attendance relationship through the `bookings` table. A separate attendance table is not needed.

## SQL Queries

The `queries.sql` file contains four PostgreSQL queries:

1. **Booking History:** Retrieves booking details with attendee and event information, including cancelled bookings.
2. **Events with No Booking History:** Finds events that have never received a booking using `NOT EXISTS`.
3. **Available Tech Events:** Finds available tech events based on the specified seat availability and date conditions.
4. **Ticket Sales and Revenue:** Calculates confirmed bookings, tickets sold, and revenue for events with more than two confirmed bookings.

## ERD Diagram

[View EventHive ERD](https://dbdiagram.io/d/EventHive-B8A3-Assignment-3-6b263ff2a0e1079a3a9a6aec)

## Technology

- PostgreSQL
- SQL
- dbdiagram.io
