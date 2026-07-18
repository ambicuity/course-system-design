# Hotel Reservation System

## The Problem

Picture a mid-size booking platform that lists 6,000 independent hotels. A guest searches "Lisbon, Aug 14-17, 2 adults," sees a handful of room types with prices, picks one, and clicks "Reserve." Somewhere between that click and the confirmation email, your system has to guarantee something a spreadsheet guarantees trivially and a distributed system does not: that the room the guest just booked actually exists for those three nights, and nobody else is holding the same room for the same dates. Get this wrong and you either sell a room twice — a guest arrives at midnight to a "sorry, we're full" — or sell it zero times, holding inventory hostage behind an overcautious lock while it sits empty.

This is a genuinely hard problem, not a CRUD form with a database behind it, because it sits at the intersection of two things that don't naturally cooperate: high-read, latency-sensitive search traffic (millions browsing dates and prices) and low-volume but strictly-consistent write traffic (decrementing a finite, shared counter of available rooms). Search wants to be cached, replicated, and eventually consistent. Booking wants to be linearizable. Treat the whole system as one undifferentiated data problem and you'll either make search too slow or booking too loose — and find out which one from angry reviews.

There's a second wrinkle that catches people off guard: a "room" here is almost never a specific physical room. Hotels sell a room *type* — "Deluxe King," "Standard Queen Two Beds" — and assign the actual room number at check-in. That single modeling decision ripples through the schema, the concurrency strategy, and the caching layer, and getting it backwards is the single most common mistake candidates make when they first sketch this system.

## Requirements and Scope

**Functional requirements**

- Search hotels by city/geo, date range, and guest count; return available room types with nightly and total price.
- Reserve a room type for a contiguous date range; produce a confirmation number.
- Cancel a reservation (subject to the hotel's cancellation policy) and release inventory.
- View, modify (change dates), and cancel an existing reservation.
- Hotel-side admin: set room-type inventory counts, block out maintenance dates, adjust nightly rates.
- Payment capture (or authorization + later capture) tied to the reservation lifecycle.

**Explicitly out of scope** (worth naming out loud so the scope doesn't balloon): loyalty points, dynamic/surge pricing, multi-property packages, group block bookings of 20+ rooms, and channel-manager sync with third-party OTAs. Each is a legitimate follow-up topic, not a foundation-layer concern.

**Nonfunctional requirements, with concrete numbers to design against**

- Scale: 6,000 hotels, ~180 rooms and ~40 room types per hotel on average (6,000 × 40 = 240,000 room-type records).
- Traffic: 25 million searches/day, 400,000 confirmed bookings/day.
- Availability target for search: 99.95% — a degraded search page loses browsing users but doesn't corrupt data.
- Correctness target for booking: zero oversells under normal load; a small oversell rate is *acceptable only if explicitly configured* by the hotel (see the overbooking deep dive).
- Latency: search p99 under 300 ms; booking confirm p99 under 800 ms (usually includes a payment round trip).
- Durability: a confirmed reservation must never silently disappear — closer to a financial ledger than a cache entry.

**Scoping questions worth asking out loud**

- Single-property site or multi-tenant marketplace (many independent hotels, like an OTA)? Changes sharding and tenancy isolation.
- Do we own payments end-to-end, or integrate a third-party processor and just track state?
- Is overbooking opt-in per hotel, or is "never oversell" a hard platform guarantee?
- What's the cancellation window, and how does it affect inventory-release timing?
- Does mid-search price staleness matter, or is a short cache window acceptable?

## Back-of-the-Envelope

Let's turn those numbers into engineering budgets.

**Search QPS.** 25,000,000 searches/day, day/night curve peaking around 3x average.

- Average = 25,000,000 / 86,400 seconds ≈ 289 QPS.
- Peak ≈ 289 × 3 ≈ 867 QPS.

That's well within a cached read path on a handful of servers — the key point is it's two to three orders of magnitude above booking QPS, which is why search and booking need separate scaling stories.

**Booking QPS.** 400,000 bookings/day.

- Average = 400,000 / 86,400 ≈ 4.6 QPS.
- Peak (heavier 5x multiplier — booking spikes run spikier than search) ≈ 23 QPS.

**Worked example — inventory row count.** Each of the 240,000 room-type records needs an availability entry per date. With a rolling 400-day horizon:

- 240,000 × 400 = 96,000,000 inventory rows.
- At ~40 bytes/row (hotel_id, room_type_id, date, counts, version): 96,000,000 × 40 bytes ≈ 3.84 GB.

That fits comfortably in memory on one cache node, which is exactly why this table is the one you fight hardest to keep small, hot, and cacheable — it's the table every search hits.

**Worked example — reservation table growth.** 400,000 bookings/day at ~200 bytes/row (guest id, hotel id, room type, dates, status, payment ref):

- Per day: 400,000 × 200 bytes ≈ 76 MB.
- Per year: 76 MB × 365 ≈ 27.7 GB.

An unremarkable, steadily-growing OLTP table — no exotic storage strategy needed for years, though you'll eventually age out old rows into cold storage.

**Worked example — search response bandwidth.** 20 hotels × ~2 KB of JSON per response ≈ 40 KB.

- At peak 867 QPS: 867 × 40 KB ≈ 34.7 MB/s of egress.

Reasonable for a CDN-fronted API, and a signal that search responses should be aggressively cacheable per (city, date-range) key rather than computed fresh on every hit.

## High-Level Architecture

A single-line summary before the diagram: requests split at the edge into a read-heavy search path (cached, denormalized) and a write-heavy booking path (strongly consistent, transactional), and they only rejoin at the shared inventory store.

```mermaid
flowchart TD
    U["Guest browser / app"] --> GW["API gateway"]
    GW --> SS["Search service"]
    GW --> BS["Booking service"]
    SS --> SC["Search cache (Redis)"]
    SC -->|"cache miss"| SDX["Search index (Elasticsearch)"]
    SDX --> HDB["Hotel & room-type DB"]
    BS --> INV["Inventory service"]
    INV --> IDB["Inventory DB (sharded by hotel_id)"]
    BS --> PAY["Payment service"]
    PAY --> PSP["External payment processor"]
    BS --> RDB["Reservation DB"]
    BS --> MQ["Event bus (booking events)"]
    MQ --> NOTIF["Notification service"]
    MQ --> SDX
```

**Search service** answers "what's available" queries against a denormalized index built from the inventory DB via async events. It's deliberately a few seconds to a few minutes stale — nobody expects a results page to reflect a change from one second ago.

**Booking service** is the only writer that touches authoritative inventory. It runs the reservation as a single transaction — check availability, decrement inventory, create the reservation row, hand off to payment — and rolls the decrement back if anything downstream fails.

**Inventory service** owns the room-type-by-date availability table, the one place where correctness matters more than latency. It's sharded by `hotel_id` so all rows for one hotel's calendar live together and a booking never coordinates across shards.

**Payment service** wraps a third-party processor (Stripe, Adyen — you would not build payment rails yourself) and exposes an idempotent charge/authorize API keyed by reservation ID.

**Event bus** propagates confirmed/cancelled events to the search index and notifications — eventual consistency is the right choice here, not just a tolerated one.

## Deep Dives

### Data model: hotels, room types, inventory-by-date, reservations

The schema has four core tables. Get this right and the hard concurrency problems become mechanical; get it wrong (tracking individual physical rooms) and every query becomes a distributed locking nightmare.

```sql
CREATE TABLE hotels (
    hotel_id        BIGINT PRIMARY KEY,
    name            VARCHAR(200) NOT NULL,
    city            VARCHAR(100) NOT NULL,
    geo_lat         DECIMAL(9,6),
    geo_lng         DECIMAL(9,6)
);

CREATE TABLE room_types (
    room_type_id    BIGINT PRIMARY KEY,
    hotel_id        BIGINT NOT NULL REFERENCES hotels(hotel_id),
    name            VARCHAR(100) NOT NULL,   -- "Deluxe King"
    max_occupancy   SMALLINT NOT NULL,
    base_price_cents INT NOT NULL
);

-- The hot table: one row per room type per calendar date
CREATE TABLE room_inventory (
    hotel_id        BIGINT NOT NULL,
    room_type_id    BIGINT NOT NULL,
    stay_date       DATE NOT NULL,
    total_rooms     SMALLINT NOT NULL,
    booked_rooms    SMALLINT NOT NULL DEFAULT 0,
    version         INT NOT NULL DEFAULT 0,      -- for optimistic concurrency
    PRIMARY KEY (hotel_id, room_type_id, stay_date)
);

CREATE TABLE reservations (
    reservation_id  BIGINT PRIMARY KEY,
    guest_id        BIGINT NOT NULL,
    hotel_id        BIGINT NOT NULL,
    room_type_id    BIGINT NOT NULL,
    check_in        DATE NOT NULL,
    check_out       DATE NOT NULL,
    status          VARCHAR(20) NOT NULL,  -- pending / confirmed / cancelled
    idempotency_key VARCHAR(64) NOT NULL UNIQUE,
    payment_ref     VARCHAR(64),
    created_at      TIMESTAMP NOT NULL DEFAULT now()
);
```

Notice `room_inventory` has no `room_number` column at all. That's deliberate, and it's the subject of the next section.

### Why you reserve a room type per date-range, not a physical room

It's tempting, especially if you've stayed in enough hotels, to model this the way it "feels" — as reserving Room 412. Resist it. Real hotels assign physical rooms at check-in, not at booking time, because rooms go out of service for repairs and upgrades happen constantly. Pin a guest to Room 412 six months out and every maintenance ticket becomes a potential double-booking incident.

Modeling at the room-*type* granularity turns "is there space" into a pure counting problem: for room type X on date D, `total_rooms - booked_rooms > 0`. That's a single row, single number, easy to lock, cache, and reason about. The hotel's property-management system (out of scope here) handles "which physical room" downstream, using your reservation as an input — the same move as an airline selling "a seat in economy" rather than seat 14C at purchase time.

### The core concurrency problem: preventing overselling

The entire hard part of this system reduces to one operation: atomically checking and decrementing a shared counter, `booked_rooms`, without two concurrent transactions both reading "1 room left" and both booking it.

**Option 1 — Pessimistic locking.** Take a row lock (`SELECT ... FOR UPDATE`) on the inventory row before checking availability, hold it through the decrement, and release on commit.

```sql
BEGIN;
SELECT total_rooms, booked_rooms
  FROM room_inventory
 WHERE hotel_id = 42 AND room_type_id = 7 AND stay_date = '2026-08-14'
 FOR UPDATE;
-- application checks total_rooms - booked_rooms > 0
UPDATE room_inventory
   SET booked_rooms = booked_rooms + 1
 WHERE hotel_id = 42 AND room_type_id = 7 AND stay_date = '2026-08-14';
COMMIT;
```

Simple, correct by construction, but every concurrent attempt for the same row serializes behind the lock. Fine at 23 peak booking QPS for one hotel; it only bottlenecks a handful of extremely popular properties (see the scaling section).

**Option 2 — Optimistic concurrency with a version column.** Read the row (no lock), compute the new value in the application, then write it back conditioned on the version not having changed.

```sql
UPDATE room_inventory
   SET booked_rooms = booked_rooms + 1,
       version = version + 1
 WHERE hotel_id = 42 AND room_type_id = 7 AND stay_date = '2026-08-14'
   AND version = :version_read_earlier
   AND booked_rooms < total_rooms;
-- application checks: did this UPDATE affect exactly 1 row?
-- 0 rows affected => someone else won the race, retry from the read
```

This avoids holding a lock across the read-write gap and scales well under light contention. Under heavy contention on one hot row, though, you get a storm of retries — the classic optimistic-concurrency failure mode.

**Option 3 — A single atomic conditional UPDATE with a database constraint (the version most production systems actually converge on).** Skip the separate read entirely and fold the check into the write:

```sql
UPDATE room_inventory
   SET booked_rooms = booked_rooms + 1
 WHERE hotel_id = 42 AND room_type_id = 7 AND stay_date = '2026-08-14'
   AND booked_rooms < total_rooms;
-- application checks affected row count:
--   1 row  => booking succeeded, proceed to create the reservation row
--   0 rows => sold out, return "no availability" to the caller
```

One round trip, no explicit lock, no version bookkeeping — the database's own write serialization gives correctness for free, since the second UPDATE re-evaluates `booked_rooms < total_rooms` against the post-first-commit value. Back it with a `CHECK (booked_rooms <= total_rooms)` constraint against any application bug that bypasses the WHERE clause. For a multi-night stay, wrap the same conditional UPDATE for every date in one transaction, rolling back entirely if any date fails.

### The double-booking race, walked through as a timeline

Here's the exact interleaving that oversells a room if you get any of the above wrong — say, if you naively do a `SELECT` followed by a separate `UPDATE` with no version check and no lock.

```mermaid
sequenceDiagram
    participant A as Guest A
    participant B as Guest B
    participant Svc as Booking service
    participant DB as Inventory row (1 room left)

    A->>Svc: Reserve room type 7, Aug 14
    Svc->>DB: SELECT booked_rooms, total_rooms
    DB-->>Svc: booked=9, total=10 (1 left)
    B->>Svc: Reserve room type 7, Aug 14
    Svc->>DB: SELECT booked_rooms, total_rooms
    DB-->>Svc: booked=9, total=10 (1 left)
    Svc->>DB: UPDATE booked_rooms = 10 (for A)
    DB-->>Svc: committed
    Svc->>DB: UPDATE booked_rooms = 10 (for B)
    DB-->>Svc: committed (no check against A's write!)
    Svc-->>A: Confirmed
    Svc-->>B: Confirmed
```

Both requests read the same "1 room left" snapshot before either commits, so both proceed, and the naive `UPDATE booked_rooms = old_value + 1` overwrites rather than compounds. The fix isn't more application-level checks — it's closing the gap between read and write entirely, which is what the conditional `UPDATE ... WHERE booked_rooms < total_rooms` does: it re-checks *current* database state, not a stale in-memory value, so the losing request correctly gets zero affected rows.

### Overbooking as a business policy knob

Airlines and hotels both oversell on purpose: a known percentage of reservations no-show or cancel late, and an empty room is lost revenue that can never be recovered. So "prevent overselling" isn't the universal requirement — "prevent overselling *beyond a hotel-configured tolerance*" is.

Model this with an `overbook_limit` per room-type-date, changing the check from `booked_rooms < total_rooms` to `booked_rooms < total_rooms + overbook_limit`. The business logic for setting that limit (historical no-show rate, season) lives entirely outside the concurrency mechanism — the database guarantee is the same atomic update, just against a different threshold.

### Search path vs. booking path — caching inventory with tolerance for staleness

Search and booking have fundamentally different consistency needs, and conflating them is a common architectural mistake: serve search directly from the authoritative, lock-guarded inventory table, and that table becomes a bottleneck for *both* millions of daily browsers and thousands of daily bookers.

Instead, split them:

```mermaid
flowchart LR
    Q["Search query"] --> Cache["Redis: availability summary\n(TTL ~2-5 min)"]
    Cache -->|"hit"| R["Return results"]
    Cache -->|"miss"| Idx["Search index / read replica"]
    Idx --> R
    Book["Booking confirm"] --> Auth["Inventory DB (authoritative)"]
    Auth -->|"async event"| Cache
```

The search cache holds a coarse "available: yes/roughly-N-left" signal per (hotel, room type, date), refreshed on a short TTL and nudged by async events on booking or cancellation. It's completely fine for search to occasionally show a room as available a few seconds after it sold out — the booking service always re-checks the authoritative table at confirm time, so a stale search result degrades to "sorry, just sold out" rather than an actual oversell. Same pattern as ticket-sales systems: cache the browse, gate the buy.

### Payment step and the reservation state machine

A reservation moves through a small number of states, and the transitions matter more than the states themselves because each transition is where money and inventory both need to move together or not at all.

```mermaid
flowchart LR
    N["No reservation"] -->|"hold inventory"| P["pending"]
    P -->|"payment succeeds"| C["confirmed"]
    P -->|"payment fails / timeout"| X["cancelled\n(inventory released)"]
    C -->|"guest cancels\nwithin policy"| X
    C -->|"no-show / stay completed"| D["completed"]
```

The `pending` state bounds how long a decrement can sit unconfirmed — you decrement `booked_rooms` the moment the guest clicks "Reserve," *before* payment clears, so a second guest sees accurate availability immediately. If payment fails or checkout is abandoned, a timeout job (say, 10 minutes) reverses the decrement and moves the reservation to `cancelled`. This trades a small window of held-but-unpaid inventory for a much better guarantee: nobody pays and then discovers the room was double-sold.

The booking API must be idempotent, because clients retry — a flaky connection, a double-tapped button, a load balancer retrying a timeout. The `idempotency_key` column is the mechanism: one UUID per booking attempt, sent with every retry; the server upserts on that column, so a repeat request returns the original confirmation instead of a second reservation.

```sql
INSERT INTO reservations (reservation_id, guest_id, hotel_id, room_type_id,
                           check_in, check_out, status, idempotency_key)
VALUES (:id, :guest, :hotel, :room_type, :in, :out, 'pending', :idem_key)
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING reservation_id;
-- if 0 rows returned, look up the existing reservation by idempotency_key
-- and return its current state instead of retrying the inventory decrement
```

### Scaling: sharding by hotel_id and handling hot hotels

Because every booking transaction for a hotel only touches that hotel's own inventory rows, `hotel_id` is a clean, natural shard key — no cross-shard transactions, no distributed two-phase commit. Route inventory and reservation tables by the same key so a booking never spans shards.

```mermaid
flowchart TD
    BS["Booking service"] --> Router["Shard router\n(hash or range on hotel_id)"]
    Router --> S1["Shard 1\nhotels 1-2000"]
    Router --> S2["Shard 2\nhotels 2001-4000"]
    Router --> S3["Shard 3\nhotels 4001-6000"]
```

The catch: not all hotels are equal. A famous 400-room flagship property during a festival weekend can see booking attempts orders of magnitude above the platform average for its shard, while neighbors sit idle — a hot-key problem a hash-based assignment doesn't fix, since the hash doesn't know which `hotel_id` is about to go viral.

Two mitigations, typically combined:

1. **Split hot inventory rows further** — shard the counter into N sub-counters (e.g., 4 of 25 rooms instead of 1 of 100), with the booking service picking one at random and retrying another on contention. This trades a small chance of a false "sold out" for much lower lock contention, resolved by periodic rebalancing.
2. **Cache-absorb the read pressure** — since search traffic dwarfs booking traffic even for a hot hotel, the search cache should absorb essentially all browsing load, so only genuine booking attempts reach the contention-sensitive row.

## Trade-offs

| Approach | Latency | Complexity | Consistency | Ops burden |
|---|---|---|---|---|
| Pessimistic row lock | Higher under contention | Low | Strong, by construction | Low; watch deadlocks |
| Optimistic (version column) | Low light, spiky heavy contention | Medium — retry logic | Strong, retry-until-success | Medium; tune backoff |
| Atomic conditional `UPDATE ... WHERE` | Low, one round trip | Low | Strong, single-statement | Low |
| Reserve-then-hold + async payment | Adds a `pending` window | Medium — timeout job | Strong at confirm; briefly held | Medium; needs timeout worker |
| Cache-backed search availability | Very low (cache hit) | Medium — invalidation pipeline | Eventually consistent | Medium; monitor drift |
| Search served from authoritative DB | High; contends with bookings | Low to build, high to run | Strong but unnecessary | High; bottlenecks both paths |

## Failure Modes and Pitfalls

- **Modeling physical rooms instead of room types.** The single most common design mistake in interviews and early-stage real systems — it forces housekeeping/maintenance scheduling into the booking transaction.
- **Read-then-write without a conditional check.** `SELECT` availability, decide in the application, then `UPDATE` unconditionally — a double-booking bug waiting for enough concurrent traffic, often surfacing first during a launch spike.
- **Treating the search cache as authoritative.** If booking trusts the cached "available" flag instead of re-checking at confirm time, cache staleness becomes an oversell rather than a harmless hiccup.
- **No idempotency key on the booking API.** Mobile clients retry, load balancers retry — without a stable dedupe key, a retried request can create a duplicate reservation.
- **No timeout on the `pending` state.** If payment hangs and the reservation never expires, held inventory is effectively lost — never sold, never released.
- **Ignoring the hot-hotel case in shard design.** A uniform hash-based shard key looks fine under synthetic load and falls over the first time one popular property drives disproportionate traffic onto its shard.
- **Forgetting cancellation windows in the concurrency model.** Releasing inventory a moment too early on a "free cancellation until 24 hours before check-in" policy can let two guests hold overlapping confirmed reservations.

## Real-World Systems

Airline and hospitality reservation systems are among the oldest examples of high-concurrency transactional computing. Sabre, built by American Airlines and IBM starting in the 1950s/60s, was one of the first large-scale real-time systems built specifically to solve the "don't oversell the same seat twice" problem, and its lineage still underpins large parts of the travel industry today.

Modern OTAs and hotel chains generally split their systems along the same search/booking boundary described above: a cache-heavy, denormalized search layer in front, backed by a much smaller, strongly-consistent reservation core — the same "browse is cache-friendly, checkout is not" pattern seen across ticketing platforms and concert-ticket drops facing the identical "many readers, one scarce shared counter" problem.

Payment processors like Stripe and Adyen, which most hotel platforms integrate rather than build in-house, standardize on idempotency keys as a first-class API concept for exactly the reason described above — retried requests are the normal case in any payment flow.

## Interview Q&A

**Q: Why not just lock the whole hotel's inventory during any booking to keep things simple?**
That serializes every booking attempt across every room type and date behind one lock, even though Room Type A on Aug 14 has nothing to do with Room Type B on Sep 2. Lock at the finest granularity correctness requires — the individual room-type-date row.

**Q: How would you handle a 5-night stay that spans a partial sellout mid-stay?**
Run the conditional `UPDATE ... WHERE booked_rooms < total_rooms` for every date in one transaction, rolling the whole thing back if any single date fails, so the guest gets all five nights or none.

**Q: What happens if the payment service is down when a guest tries to confirm?**
The reservation stays `pending` with inventory already held; the client sees a retry prompt, and a timeout worker releases the hold if payment never lands — inventory isn't lost, and the guest isn't charged for an unconfirmed stay.

**Q: How do you prevent a retried "Confirm" click from creating two reservations?**
A client-generated idempotency key enforced as a unique constraint server-side; the server upserts on that key and returns the original result on any repeat instead of re-running the booking logic.

**Q: How would you handle a hotel that suddenly goes viral and sees 1000x normal booking attempts in an hour?**
Split the hot counter into sub-counters to spread contention, serve that hotel's search traffic entirely from cache so only genuine booking attempts reach the database, and consider a short holding queue if demand still exceeds what the sub-counters can serialize.

**Q: Is eventual consistency ever acceptable on the booking write path itself?**
Not for the decrement-and-confirm step, which needs strong consistency because money and a scarce resource move together. Everything downstream of a confirmed booking — search updates, emails, analytics — can be eventually consistent without correctness risk.

**Q: How do you decide the overbooking limit for a given hotel and room type?**
A business/analytics input, typically derived from historical no-show and cancellation rates — it plugs into the same atomic conditional update as a configurable threshold rather than requiring a different mechanism.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Room type | A specific physical room | An abstract inventory category (e.g., "Deluxe King") reserved as a fungible unit; physical rooms are assigned later, at check-in |
| Overbooking | Always a bug or accident | A deliberate, configurable policy selling slightly more capacity than physically exists, sized to expected no-show rates |
| Idempotency key | Just a request ID for logging | A client-generated, server-enforced token that lets a retried request return the original result instead of re-executing |
| Optimistic concurrency | The same thing as "no locking" | Reads happen lock-free, but writes are conditioned on a version check and retried on conflict |
| Pessimistic locking | Always slower than optimistic | A lock held from read through write; correct by construction, often faster than optimistic retries under heavy contention |
| Eventual consistency | Means "the data is often wrong" | Replicas converge given no further writes, with a bounded, not unbounded, staleness window |
| Sharding by hotel_id | Just splitting the database into pieces | Routing all data and transactions for a hotel to one partition so no booking transaction spans shards |
| Hot key / hot shard | A rare edge case not worth designing for | A partition receiving disproportionate load, often from one popular entity, needing sub-partitioning or caching |
| Pending reservation state | An unnecessary extra step before confirming | A time-bounded inventory hold taken before payment clears, so availability reflects the attempt immediately |
| Search-path caching | The same caching strategy as the booking path | A loose, short-TTL cache for browse traffic, decoupled from the strongly-consistent table booking alone touches |

## Further Reading

- [Amazon DynamoDB conditional writes documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html) — canonical reference for atomic conditional-update semantics behind any inventory decrement.
- [Stripe API idempotent requests documentation](https://docs.stripe.com/api/idempotent_requests) — the industry-standard treatment of idempotency keys for payment APIs.
- [PostgreSQL documentation: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — authoritative reference on `SELECT ... FOR UPDATE` and transaction isolation.
- [Martin Kleppmann, "Designing Data-Intensive Applications," Chapter 7 (Transactions)](https://dataintensive.net/) — rigorous treatment of isolation levels and the read-then-write anomaly.
- [AWS Builders' Library: "Using load shedding to avoid overload"](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/) — practical guidance on backpressure, relevant to the hot-hotel scenario.
