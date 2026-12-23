# Airline Flights and Tickets: SQL Case Study

Analysis of flights, ticket sales and passengers across a five-table relational database, using PostgreSQL. This is a small practice dataset: 16 flights, 54 tickets, 25 passengers, 5 airlines and 5 airports.

**Tools:** PostgreSQL, pgAdmin

## Data model

```mermaid
erDiagram
    AIRPORTS ||--o{ FLIGHTS : "origin / destination"
    AIRLINES ||--o{ FLIGHTS : operates
    FLIGHTS ||--o{ TICKETS : has
    PASSENGERS ||--o{ TICKETS : buys
```

## Questions answered

- Which airport has the most departures, and which airline leads at each airport?
- How do airlines rank by revenue and tickets sold?
- Which flight had the highest ticket price on each route?
- Who is the top spender in each frequent flyer tier?
- Which airline does each passenger use most?
- Which flights are short, medium or long?

## Key findings

- **Delta Airlines leads on revenue and volume**, with 93,600 from 16 tickets.
- **Emirates earns more per ticket.** It ranks second with 83,400 from 11 tickets, the same number sold by British Airways (71,700) and Air India (71,400).
- **Indira Gandhi International Airport is the busiest**, with 4 of the 16 departures.
- **The top spender is a Silver member, not a Platinum one.** Meera Iyer (Silver) spent 26,900, against 24,700 for the top Platinum passenger.

## SQL skills used

- Joins across up to four tables, including joining `Airports` twice for origin and destination
- Window functions: `RANK() OVER (PARTITION BY ...)`
- Common table expressions (CTEs) and subqueries
- A PL/pgSQL function, `airline_tracker`, that returns all flights for a given airline
- Date and time arithmetic with `CASE`

## Files

| File | Description |
|---|---|
| `Flights_InsertData.sql` | Creates the five tables and loads the data |
| `dataexploration_flights.sql` | Analysis queries, each with a comment stating the question |

## How to run

1. Create a database in PostgreSQL 16 or later.
2. In `Flights_InsertData.sql`, replace `DATETIME` with `TIMESTAMP` (PostgreSQL has no `DATETIME` type), then run it.
3. Run the queries in `dataexploration_flights.sql`. The `airline_tracker` function is commented out, so uncomment it to try it.
