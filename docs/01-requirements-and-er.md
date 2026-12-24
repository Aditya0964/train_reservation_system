# Train Reservation System: Requirements and ER Design

## 1. Scope

**A user can**
1. Search trains between two stations on a date, with seats free per class for that leg.
2. Book 1 to 6 passengers on one train run, in one class.
3. Get a confirmed berth, or join the waitlist if none is free for the leg.
4. Cancel one passenger or the whole booking, and get a refund.
5. Look up a booking by PNR.

**An admin can** define trains, routes and coaches, open runs for a date, and view occupancy and revenue.

**Out of scope:** RAC, Tatkal, quotas, dynamic pricing, live tracking, real payments.

## 2. Business rules

| # | Rule | Enforced by |
|---|---|---|
| R1 | A berth is never held by two passengers on overlapping legs of the same run | Exclusion constraint |
| R2 | A berth freed at a station can be sold from that station onwards | Half-open ranges `[from, to)` |
| R3 | The boarding stop comes before the destination | `CHECK (from_seq < to_seq)` |
| R4 | Both stops belong to the run being booked | Composite foreign keys to `run_stop` |
| R5 | A train has at most one run per date | `UNIQUE (train_id, run_date)` |
| R6 | A booking has 1 to 6 passengers | `CHECK` on `passenger_no`, plus the booking procedure |
| R7 | An allotted berth is on the right train and in the booked class | Booking procedure |
| R8 | On cancellation, the earliest waitlisted passenger whose leg fits gets the berth | Cancellation procedure |
| R9 | Retrying a payment never charges twice | `UNIQUE (idempotency_key)` |
| R10 | Bookings are cancelled, never deleted | No `ON DELETE CASCADE` on bookings |

**R1 and R2 example:** the stops are Delhi (1), Mathura (2), Kota (3), Vadodara (4), Mumbai (5).
Delhi to Kota is `[1,3)` and Kota to Mumbai is `[3,5)`. They don't overlap, so one berth serves both.
Mathura to Vadodara is `[2,4)`, which overlaps both, so it needs another berth.

## 3. ER diagram

```mermaid
erDiagram
    TRAIN ||--o{ TRAIN_RUNNING_DAY : "runs on"
    TRAIN ||--o{ ROUTE_STOP : "has route"
    STATION ||--o{ ROUTE_STOP : "appears in"
    TRAIN ||--o{ COACH : "has"
    COACH_CLASS ||--o{ COACH : "classifies"
    COACH_CLASS ||--o{ BERTH_LAYOUT : "defines"
    COACH ||--o{ SEAT : "contains"
    TRAIN ||--o{ TRAIN_RUN : "operates"
    TRAIN_RUN ||--o{ RUN_STOP : "stops at"
    STATION ||--o{ RUN_STOP : "appears in"
    APP_USER ||--o{ BOOKING : "makes"
    TRAIN_RUN ||--o{ BOOKING : "is booked in"
    COACH_CLASS ||--o{ BOOKING : "chosen for"
    RUN_STOP ||--o{ BOOKING : "boarding or destination"
    BOOKING ||--|{ BOOKING_PASSENGER : "includes"
    BOOKING_PASSENGER ||--o| SEAT_ALLOCATION : "holds"
    SEAT ||--o{ SEAT_ALLOCATION : "allotted in"
    BOOKING_PASSENGER ||--o| WAITLIST_ENTRY : "waits in"
    BOOKING ||--o{ PAYMENT : "paid by"
    BOOKING ||--o{ BOOKING_AUDIT : "logged in"

    STATION {
        int station_id PK
        string code UK
        string name
        string city
    }
    TRAIN {
        int train_id PK
        string train_no UK
        string name
    }
    TRAIN_RUNNING_DAY {
        int train_id PK, FK
        int day_of_week PK
    }
    ROUTE_STOP {
        int train_id PK, FK
        int stop_seq PK
        int station_id FK
        int arrival_offset_min
        int departure_offset_min
        int distance_km
    }
    COACH_CLASS {
        string class_code PK
        string name
        decimal base_fare
        decimal fare_per_km
    }
    BERTH_LAYOUT {
        string class_code PK, FK
        int berth_no PK
        string berth_type
    }
    COACH {
        int coach_id PK
        int train_id FK
        string class_code FK
        string label
    }
    SEAT {
        int seat_id PK
        int coach_id FK
        int berth_no
    }
    TRAIN_RUN {
        bigint run_id PK
        int train_id FK
        date run_date
        string status
    }
    RUN_STOP {
        bigint run_id PK, FK
        int stop_seq PK
        int station_id FK
        timestamp arrives_at
        timestamp departs_at
        int distance_km
    }
    APP_USER {
        bigint user_id PK
        string email UK
        string password_hash
        string full_name
    }
    BOOKING {
        bigint booking_id PK
        string pnr UK
        bigint user_id FK
        bigint run_id FK
        string class_code FK
        int from_seq FK
        int to_seq FK
        timestamp booked_at
    }
    BOOKING_PASSENGER {
        bigint booking_id PK, FK
        int passenger_no PK
        string name
        int age
        string gender
        decimal fare_charged
        timestamp cancelled_at
    }
    SEAT_ALLOCATION {
        bigint booking_id PK, FK
        int passenger_no PK, FK
        int seat_id FK
        bigint run_id FK
        int from_seq FK
        int to_seq FK
        int4range segment
    }
    WAITLIST_ENTRY {
        bigint booking_id PK, FK
        int passenger_no PK, FK
        bigint queue_no UK
    }
    PAYMENT {
        bigint payment_id PK
        bigint booking_id FK
        string kind
        decimal amount
        string status
        string idempotency_key UK
        timestamp created_at
    }
    BOOKING_AUDIT {
        bigint audit_id PK
        bigint booking_id FK
        string action
        json details
        timestamp logged_at
    }
```

## 4. Functional dependencies

| Table | Dependencies |
|---|---|
| station | station_id → code, name, city; code → station_id |
| train | train_id → train_no, name; train_no → train_id |
| route_stop | (train_id, stop_seq) → station_id, offsets, distance; (train_id, station_id) → stop_seq |
| coach_class | class_code → name, base_fare, fare_per_km |
| berth_layout | (class_code, berth_no) → berth_type |
| coach | coach_id → train_id, class_code, label; (train_id, label) → coach_id |
| seat | seat_id → coach_id, berth_no; (coach_id, berth_no) → seat_id |
| train_run | run_id → train_id, run_date, status; (train_id, run_date) → run_id |
| run_stop | (run_id, stop_seq) → station_id, times, distance; (run_id, station_id) → stop_seq |
| booking | booking_id → pnr, user_id, run_id, class_code, from_seq, to_seq, booked_at; pnr → booking_id |
| booking_passenger | (booking_id, passenger_no) → name, age, gender, fare_charged, cancelled_at |
| seat_allocation | (booking_id, passenger_no) → seat_id; **booking_id → run_id, from_seq, to_seq** |

Assumption: a route visits each station at most once.

## 5. Design decisions to defend in interviews

**Why is `berth_type` not in `seat`?**
Lower, middle or upper depends on the class layout and berth number, not on the individual seat. Storing it in every seat would repeat it for every coach.

**Why does `run_stop` exist when `route_stop` has the route?**
`route_stop` is the current timetable. `run_stop` is what was scheduled for one date. If the timetable changes, old bookings must keep their original stops. It also lets a foreign key enforce R4.

**Is every table in 3NF?**
No: `seat_allocation` is a deliberate exception. `booking_id → run_id, from_seq, to_seq` depends on only part of its key, so it breaks 2NF. An exclusion constraint can only see columns in its own table, so R1 needs these copied. To stop the copies drifting, a composite foreign key ties `(booking_id, run_id, from_seq, to_seq)` to the same columns in `booking`.

**Why is there no passenger status column?**
It can be derived: cancelled if `cancelled_at` is set, confirmed if an allocation exists, waitlisted if a waitlist row exists. A view exposes it. Waitlist position is also computed, with a window function.

**Why store `fare_charged` when fare can be calculated?**
Rates change. The amount charged is a historical fact.

## 6. Day 2 exercise

Normalize this flat ticket table yourself, using the dependencies above:

```
TICKET(pnr, booked_at, user_email, user_name, train_no, train_name, run_date,
       from_code, from_name, to_code, to_name, class_code, fare_per_km,
       passengers[ passenger_no, name, age, coach_label, berth_no, berth_type ])
```

1. Which attribute breaks 1NF, and what is the key once it is fixed?
2. List the partial dependencies, then decompose to 2NF.
3. List the transitive dependencies, then decompose to 3NF.
4. Give one insert, one update and one delete anomaly in the flat table.
