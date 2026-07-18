# Stock Exchange

## The Problem

You're asked to build the matching core of an electronic equities exchange: the system that takes in buy and sell orders from thousands of trading firms, decides which orders trade against each other and at what price, and tells the world what just happened. On paper this sounds like a queue and a sorted list. In practice it is one of the least forgiving systems in software engineering, because every one of the usual "just scale it out" tricks is unavailable to you.

The difficulty isn't volume — a modern exchange handles a few million messages per second at peak, well within reach of a single well-tuned server. The difficulty is that correctness has a legal and financial definition, not just a functional one. Two orders resting at the same price must trade in the order they arrived, to the microsecond, because a pension fund and a proprietary trading firm are both paying for that guarantee. The system must produce the *same* sequence of trades if you replay the same inputs, because regulators, clearinghouses, and your own disaster-recovery site all depend on that determinism. And it must do all of this while responding in low single-digit microseconds, because firms colocate servers in your data center specifically to shave nanoseconds off the trip.

So the real design problem is: how do you build a system that is simultaneously ultra-low-latency, perfectly deterministic, provably fair, and fault-tolerant — when those four properties normally trade off against each other? Most distributed-systems instincts (replicate for availability, shard for throughput, use eventual consistency for speed) actively fight you here. Most of this lesson is about why the standard answer is to *avoid* distributing the hot path at all, and to get your safety net from something other than the usual replication playbook.

## Requirements and Scope

**Functional requirements**

- Accept new orders, cancels, and modifications from many trading participants through an order gateway.
- Support **limit orders** (rest on the book until the price is at least as good as the limit) and **market orders** (cross the spread immediately against whatever the book offers); a real system adds IOC and FOK, treated here as extensions.
- Match orders per **price-time priority**: better prices trade first; equal prices trade in arrival order.
- Run pre-trade **risk checks** (buying power, position limits, fat-finger checks) before an order can rest or match.
- Publish **market data** — trade prints and book updates — to subscribers in real time.
- Emit a durable, sequenced, replayable record of every event for audit and downstream clearing/settlement.

**Non-functional requirements (with example numbers we'll use throughout)**

- **Latency**: median order-to-ack inside the matching engine under 10 microseconds; gateway-in to market-data-out under 500 microseconds end to end.
- **Determinism**: replaying the same input sequence must always produce byte-identical output.
- **Fairness**: no order may be reordered relative to its arrival sequence for any operational reason (load, retries, failover).
- **Durability**: zero acknowledged-order loss; every accepted order and execution is persisted before it's final.
- **Availability**: effectively 100% during the session for a given symbol — a multi-second outage is a front-page incident.
- **Scale target for this lesson**: 8,000 listed symbols, 50,000 orders/sec sustained, bursting to 500,000 orders/sec at the open and close.

**Scoping questions worth asking in an interview**

- Are we building the matching engine itself, or an API layer that routes to someone else's exchange (very different problem)?
- Single asset class (cash equities) or also derivatives, which add more complex order types and cross-margining?
- Do we need to model a **dark pool** or hidden liquidity, or is everything lit (fully visible in the book)?
- What's the disaster-recovery requirement — active-active across data centers, or a failover window measured in seconds?
- Do colocated, ultra-low-latency clients need different treatment from retail order flow, or is one gateway tier enough?

## Back-of-the-Envelope

**Worked example: inbound order bandwidth.** At peak, 500,000 orders/sec arrive, each order message (symbol, side, price, quantity, client ID, order type, timestamp) serialized to roughly 200 bytes.

```
500,000 orders/sec * 200 bytes = 100,000,000 bytes/sec = 100 MB/s ≈ 800 Mbps
```

That's comfortably inside a single 10 Gbps NIC — inbound bandwidth is not the bottleneck; message *processing* latency is.

**Worked example: execution and market-data fan-out volume.** Assume 20% of peak orders produce a trade execution (100,000 executions/sec), and each generates 3 downstream market-data messages on average (a trade print plus a best-bid/ask update on each side):

```
100,000 executions/sec * 3 messages = 300,000 market-data messages/sec
300,000 messages/sec * 150 bytes ≈ 45 MB/s of raw multicast traffic at peak
```

Fan this out to 2,000 subscriber connections and you're pushing ~90 GB/s in aggregate before any conflation (batching of updates) kicks in — which is why conflation is not optional, only a design choice about where it happens (see Deep Dives).

**Worked example: daily and yearly log storage.** Take a sustained average of 50,000 orders/sec across a 6.5-hour trading session:

```
6.5 hours * 3,600 s/hour = 23,400 seconds
50,000 orders/sec * 23,400 s = 1,170,000,000 order events/day
1,170,000,000 * 200 bytes ≈ 234 GB/day for the input (order) log
```

Add a comparable-sized output (execution) log and call it ~400 GB/day combined. Over roughly 250 trading days a year:

```
400 GB/day * 250 days = 100 TB/year
```

That's trivial for spinning disk or object storage — the log is never the storage bottleneck; only the write-latency of appending on the hot path is a concern.

**Worked example: order book memory and sharding.** Assume each of the 8,000 symbols carries roughly 500 resting orders per side, each a compact ~100-byte struct:

```
8,000 symbols * 500 orders/side * 2 sides = 8,000,000 resting orders
8,000,000 * 100 bytes ≈ 800 MB
```

The whole live book fits in under a gigabyte of RAM — a crucial, often-missed insight: **the working set is small enough to live entirely in one process's memory**, which is exactly what lets you avoid a database on the hot path. A single-threaded core processing ~2 million operations/sec could handle the 500,000/sec system peak on one core *if* load were even — it isn't, since the top ~100 symbols routinely carry 30-40% of volume. So you still shard by symbol, not for raw throughput but to isolate a hot symbol from starving quieter ones, sizing each shard for its own worst case rather than the system average.

## High-Level Architecture

Here's the shape of the system end to end — orders flow in from the left, get sequenced and matched, and results fan out to the right.

```mermaid
flowchart LR
    C["Trading clients"] --> GW["Order gateway cluster"]
    GW --> RISK["Pre-trade risk check"]
    RISK --> SEQ["Sequencer"]
    SEQ --> ME1["Matching engine — shard A"]
    SEQ --> ME2["Matching engine — shard B"]
    ME1 --> LOG["Event log (input + output)"]
    ME2 --> LOG
    ME1 --> MDP["Market data publisher"]
    ME2 --> MDP
    MDP --> TAPE["Consolidated tape / SIP"]
    MDP --> SUBS["Subscriber feeds (L1/L2/L3)"]
    LOG --> CLEAR["Clearing & settlement (batch)"]
    LOG --> DROP["Drop copy / audit trail"]
```

**Order gateway cluster** terminates client sessions (FIX or a proprietary binary protocol), validates message shape and entitlements, and forwards orders inward. Gateways are stateless and horizontally scaled — not on the deterministic hot path, just relays.

**Pre-trade risk check** enforces buying power, position/order-size limits, and fat-finger protection, using an in-memory per-account limit cache rather than a database round trip, since it must complete in single-digit microseconds.

**Sequencer** assigns a single, strictly increasing sequence number to every accepted order, cancel, and modify. This is what makes fairness and determinism possible — everything downstream operates on "the event at sequence number N," never on wall-clock arrival order.

**Matching engine shards** each own a disjoint set of symbols, hold that symbol's book fully in memory, and apply events strictly in sequence order, single-threaded per shard.

**Event log** is an append-only, durable record of every input event and execution — the foundation for replay, audit, and failover.

**Market data publisher** turns execution and book-state changes into tiered feeds (L1/L2/L3), with conflation to control fan-out volume.

**Clearing/settlement** and **drop copy/audit** are downstream, non-latency-critical consumers of the event log, reading it asynchronously, in batch, hours later.

## Deep Dives

### Latency budget and why the hot path lives in one process

Start by writing down where the microseconds go. A realistic end-to-end budget for order-to-market-data-out might look like:

| Stage | Budget |
|---|---|
| Network in (client → gateway) | 1-5 µs (colocated) to milliseconds (remote) |
| Gateway parse + session validation | ~1 µs |
| Risk check | ~1-2 µs |
| Sequencer assign + fan-out | ~1 µs |
| Matching engine (book lookup + match + book update) | ~1-3 µs |
| Event log append (fire-and-forget to durable store) | overlapped, not blocking the ack |
| Market data encode + publish | ~1-2 µs |

Risk check through matching totals maybe 5-10 microseconds — and a single network hop across a data center costs 1-2 microseconds each way, even on excellent hardware. **Every extra hop on the hot path is a tax paid on every order, forever.** That's why real engines keep risk checks, the book, and matching logic in one process's memory instead of calling a separate service: a "simple" microservice split adding two round trips can double your latency budget for zero benefit. Wherever a requirement is measured in microseconds, the architecture looks more like game-engine or embedded design than web backend design: pre-allocate memory, avoid GC pauses and locks, and treat a network call as something you do only where you must.

### Order lifecycle: gateway to execution

Here's a single order's path through the system, showing the components that must all agree on ordering.

```mermaid
sequenceDiagram
    participant CL as Client
    participant GW as Gateway
    participant RK as Risk check
    participant SQ as Sequencer
    participant ME as Matching engine
    participant LG as Event log
    participant MD as Market data

    CL->>GW: New order (buy 100 XYZ @ 50.10)
    GW->>RK: Validate + check limits
    RK-->>GW: Approved
    GW->>SQ: Submit order
    SQ->>SQ: Assign sequence number N
    SQ->>ME: Deliver event N
    ME->>ME: Match against resting book
    ME->>LG: Append execution (async, durable)
    ME->>MD: Publish trade + book delta
    ME-->>GW: Execution report
    GW-->>CL: Ack / fill notification
```

The detail worth internalizing: the ack happens *after* matching, not before — an exchange never says "accepted" and later "sorry, rejected," since that would let two clients both believe they hold priority for the same liquidity. The log append is async because durable persistence must not sit on the critical path to the ack; durability is recovered through replay and replica confirmation (below), not by blocking every order on disk I/O.

### The order book: price-time priority and data structures

The order book for one symbol is really two structures, one per side (bids and asks), each a collection of **price levels**, and each price level a **FIFO queue** of resting orders.

```mermaid
flowchart TD
    BOOK["Order book: XYZ"] --> BID["Bid side (sorted high to low)"]
    BOOK --> ASK["Ask side (sorted low to high)"]
    BID --> P1["50.12 — FIFO: [order A, order D]"]
    BID --> P2["50.11 — FIFO: [order B]"]
    BID --> P3["50.10 — FIFO: [order C, order E, order F]"]
    ASK --> P4["50.13 — FIFO: [order G]"]
    ASK --> P5["50.15 — FIFO: [order H, order I]"]
```

**Price-time priority** means a new aggressive order trades against the best price level first, and within that level, against whichever order arrived earliest (front of the queue). That's the entire matching algorithm — the complexity all lives in making it fast.

The natural structure is a **sorted map from price to a FIFO queue** (a balanced tree or skip list, each node a doubly linked list), plus a **hash map from order ID to a pointer into that list**. This gives: insert O(log P) where P is the small number of distinct price levels; cancel O(1) via the order-ID map; peek best price O(1) with cached top-of-book pointers; sweep k resting orders at one level O(k).

**Worked example: matching a marketable order.** Suppose the book above receives a sell order for 250 shares at 50.10 (marketable, since it crosses the best bid of 50.12). It sweeps: fills 100 against order A and 80 against order D at 50.12 (price improvement for the seller), exhausting that level, then fills 70 against order B at 50.11, leaving order B resting with 30 shares. Three executions are generated, preserving FIFO order, and the top of book becomes 50.11 (partial) / 50.13.

Production engines often flatten this further into **arrays indexed by price tick**, since equities trade in fixed cent increments within a bounded range — turning O(log P) lookup into O(1) indexing at the cost of some over-provisioned memory. Memory for guaranteed-O(1) latency is a trade that recurs throughout this domain.

### Determinism: single-threaded matching over a sequenced stream

The single most important design decision in this system is: **the matching engine for a given symbol is single-threaded and consumes one sequenced stream of events.** No locks, no concurrent mutation of the book, no thread pool "for performance." That sounds like it leaves performance on the table, and in a narrow sense it does — but it buys predictable tail latency (no lock contention or scheduler jitter) and, more importantly, **determinism**: the same ordered input always produces bit-identical output, on any machine, any number of times.

Determinism is what makes replay-based recovery possible (a replica consuming the same sequence from the start reaches the exact same state, no consensus needed), regulatory audit possible (prove exactly why order X traded against order Y), and testing possible (replay a real day's input against a new build before shipping).

The corollary: concurrency moves to the *boundaries*, not the core. Parallelize across symbols (each shard single-threaded internally, shards concurrent) and parallelize gateway/risk work upstream of the sequencer — but never let two threads touch the same book, and never let the outcome depend on wall-clock time or scheduling.

### Fault tolerance: event sourcing and hot-hot replicas

Given the constraint above — no locks, no distributed consensus inside the hot path — how do you survive a server dying mid-session? The answer is **event sourcing plus hot-hot ("active-active shadow") replication**, not conventional leader-election-based replication.

```mermaid
flowchart LR
    SEQ["Sequencer"] --> PRI["Primary matching engine"]
    SEQ --> SEC["Hot standby matching engine"]
    PRI --> LOGP["Primary output log"]
    SEC --> LOGS["Standby output log"]
    PRI -.->|"heartbeat"| MON["Failover monitor"]
    SEC -.->|"heartbeat"| MON
    MON -->|"promote on primary failure"| SEC
```

Every sequenced event is delivered to a primary engine and, in parallel, to standby engines that replay the *identical* sequence and independently arrive at the identical state — because matching is deterministic, this needs no communication with the primary. Only the primary's executions are published normally; the standby's output is discarded or used as a consistency check. On primary failure, a monitor promotes a standby already caught up to the last processed sequence number and gateway connections fail over — the gap to fill is microseconds to low milliseconds, not a full state transfer.

This differs from typical database HA — no WAL shipping, no follower lagging seconds behind — because both replicas independently compute the same answer from the same feed. Single-threaded matching isn't a performance compromise; it's what makes this failover cheap.

### Market data publication: tiers, conflation, and fanout

Market data is published in tiers of increasing detail and increasing bandwidth cost:

- **L1 (top of book)**: best bid, best ask, last trade price and size — tiny, update-frequent, consumed by almost everyone.
- **L2 (aggregated depth)**: total size resting at each price level, several levels deep, without individual orders.
- **L3 (full order-by-order depth)**: every resting order individually identifiable, typically only offered to sophisticated or colocated participants who need queue position.

```mermaid
flowchart TD
    ME["Matching engine"] --> RAW["Raw event stream (every book change)"]
    RAW --> L3["L3 feed (order-level, low conflation)"]
    RAW --> AGG["Price-level aggregator"]
    AGG --> L2["L2 feed (depth-of-book)"]
    AGG --> L1["L1 feed (top-of-book only)"]
    L1 --> CONF["Conflation buffer (e.g. 10-50 ms window)"]
    CONF --> RETAIL["Retail / web subscribers"]
    L1 --> DIRECT["Direct low-latency subscribers (no conflation)"]
```

**Conflation** coalesces multiple rapid updates to the same price level into one "current state" message. If the best bid moves three times in a millisecond, a conflated feed sends the final value once — keeping the earlier fan-out number (tens of GB/s raw) tractable for consumers who don't need every tick, while premium low-latency subscribers get the unconflated stream. Conflation happens as close to the subscriber as possible, never inside the matching engine — the engine always emits full truth; downstream fanout decides how much each consumer sees.

**Fairness and colocation.** The sequencer orders every participant — public internet or racked next to the engine — strictly by sequence number, not by whose packet the NIC received first. Exchanges still sell **colocation** because physical distance is real latency, and a firm 30 miles away is disadvantaged by the speed of light regardless of sequencer fairness. Whether that's "fair" is a policy question — the sequencer's guarantee is about *processing* order, not *network transit time*.

**After-hours settlement.** After close, the event log feeds a batch pipeline: clearing, settlement instructions (T+1/T+2), and regulatory reporting, reading the same durable log asynchronously with no latency pressure. A system with a brutal microsecond budget in one part of its life can run an overnight batch job against the same data in another.

## Trade-offs

**Matching engine concurrency model**

| Approach | Latency | Determinism | Complexity | Ops burden |
|---|---|---|---|---|
| Single-threaded per symbol shard | Lowest | Perfect, trivially reproducible | Low, but needs careful sharding | Low; hot-symbol isolation needed |
| Multi-threaded, fine-grained locks | Higher (contention) | Weak — depends on scheduling | High (deadlock risk) | High — hard to debug races |
| Distributed consensus (Raft) per symbol | Much higher (multi-node round trip) | Strong once committed | High (leader election) | Moderate, well-understood |
| Actor model per symbol | Near single-threaded | Good if strictly sequential | Moderate | Moderate |

**Market data distribution transport**

| Approach | Latency | Complexity | Cost | Fits best |
|---|---|---|---|---|
| Multicast UDP | Lowest | Moderate (gap recovery needed) | Low bandwidth, needs multicast network | Colocated professional subscribers |
| TCP fanout per connection | Higher | Low | Scales per connection | Smaller subscriber counts |
| Pub/sub broker + WebSocket bridge | Higher still | Low to build | Moderate | Retail, conflated feeds |

The pattern repeats: closer to the matching engine's hot path, you sacrifice conventional reliability and simplicity for latency and determinism; further downstream, you spend that saved budget on convenience, standard tooling, and easier operations.

## Failure Modes and Pitfalls

- **Clock skew breaking replay.** If matching logic depends on wall-clock time instead of sequence-relative logical time, replay on a different machine produces different results. Anything affecting matching outcome must derive from the sequence stream, never a local clock.
- **Garbage-collection pauses.** A matching engine that allocates on the hot path in a GC'd language can hit multi-millisecond pauses — orders of magnitude past budget. Avoid GC languages on the hot path, or pre-allocate and stop allocating once trading starts.
- **Split-brain on failover.** If a partition lets both the old primary and a promoted standby believe they're authoritative, both publish executions — duplicate trades. A fencing mechanism that definitively marks one instance dead is required, not just a heartbeat timeout.
- **Gateway retries causing duplicate orders.** A client that times out and retries without a client order ID for deduplication creates a phantom duplicate position. Idempotency keys at the gateway are not optional.
- **Conflation storms.** During extreme volatility, undersized conflation windows let subscribers fall behind and trade on stale quotes — worse than slowness, since it still looks live. Feeds need an explicit "you're behind, discard state" signal.
- **Sequencer as an unexamined single point of failure.** Treating it as "just a counter" ignores that its failure halts the exchange — it needs the same hot-standby treatment as the matching engine.
- **Self-trade / wash trading.** Without an explicit check, a participant's own buy and sell orders can match each other — prohibited in most markets, and must be handled explicitly, not assumed away.

## Real-World Systems

**Nasdaq** operates one of the most studied electronic matching architectures in the industry, with publicly documented binary protocols (ITCH for market data, OUCH for order entry) — a good primer on how much information a real depth-of-book feed carries.

**LMAX Exchange**, a UK-based FX and derivatives venue, is well known in engineering circles because its architects publicly described the "LMAX Architecture": a single-threaded business-logic core fed by a lock-free ring buffer (the open-sourced Disruptor library), chosen for deterministic, low-jitter processing without locking complexity.

**IEX**, made famous by *Flash Boys*, built its business around a deliberate "speed bump" — a coil of fiber adding fixed delay to incoming orders to neutralize a class of latency-arbitrage strategies — illustrating that the interesting design decision is sometimes to make latency *uniform* rather than minimal.

**CME Group**, primarily a derivatives exchange, is a major public example of colocation-as-a-service and publishes extensive market-data documentation describing multicast distribution and conflation at real production scale.

## Interview Q&A

**Q: Why not put the order book in a database or cache like Redis?**
The latency budget (single-digit microseconds) doesn't allow a network hop or serialization round trip, and the whole book fits in a few hundred megabytes in one process. A single-threaded in-memory structure already gives perfect consistency for free.

**Q: How do you fail over the matching engine without losing or duplicating trades?**
Run a deterministic standby consuming the same sequenced stream in parallel; on primary failure, promote the standby (already caught up to microseconds of lag) and fence off the old primary so it can never publish again.

**Q: How would you shard across symbols, and what happens with a hot symbol?**
Shard by symbol so each shard is single-threaded and independent, sizing shards by worst-case per-symbol load rather than system average, and isolate the hottest symbols onto dedicated shards so they don't starve quieter ones.

**Q: What does the sequencer actually buy you, and what if it becomes slow?**
It establishes one unambiguous notion of "who was first," the foundation of fairness and determinism; if it's slow every downstream stage inherits that latency, so it needs its own hot-standby failover, not afterthought treatment.

**Q: How do you scale market data to thousands of subscribers without linear bandwidth blow-up?**
Publish tiered feeds (L1/L2/L3) so subscribers only pay for the detail they need, and conflate rapid updates for those who don't require every intermediate tick.

**Q: Why is determinism prioritized over raw throughput in this design?**
Because it's what makes replay-based recovery, dispute resolution, and audit possible at all — a faster engine that gives a different answer on replay isn't a usable exchange.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Order book | A single sorted list of prices | Per-symbol, per-side structure of price levels, each holding a FIFO queue of resting orders |
| Price-time priority | Orders match by price only | Better price wins first; among equal prices, earliest arrival wins |
| Matching engine | Any service that processes trades | The single-threaded, deterministic component applying price-time priority to a sequenced stream for one symbol |
| Sequencer | An optional logging step | Assigns the single canonical order to every event — the foundation of fairness and determinism, not a side effect |
| L1/L2/L3 market data | Just "more data" at each level | L1 is top-of-book only, L2 is aggregated depth, L3 is order-level depth — distinct products with different access rules |
| Conflation | Data loss or corruption | Deliberate coalescing of rapid updates into one "current state" message, applied downstream, not inside the engine |
| Hot-hot replica | A passive backup copying logs later | A replica concurrently processing the same live stream, independently computing the same state, promotable with negligible lag |
| Colocation | Just "a fast internet connection" | Renting rack space inside the exchange's own data center to minimize transit time — a commercial product |
| IOC / FOK | Different names for "market order" | IOC fills what it can and cancels the rest; FOK fills entirely or cancels fully — both distinct from a plain market order |
| Self-trade prevention | An edge case that rarely matters | A mandatory check preventing a participant's own buy and sell orders from executing against each other |
| Drop copy | A backup of the trade database | A real-time, read-only replica of a participant's own execution reports, independent of their trading connection |
| Consolidated tape | The exchange's internal trade log | A public feed aggregating trades and quotes across all venues trading a symbol, used for best-execution comparisons |

## Further Reading

- [The LMAX Architecture — Martin Fowler](https://martinfowler.com/articles/lmax.html) — canonical write-up of single-threaded, ring-buffer-based matching design and its reasoning.
- [LMAX-Exchange/disruptor on GitHub](https://github.com/LMAX-Exchange/disruptor) — the open-sourced lock-free ring buffer that popularized "mechanical sympathy" in low-latency systems.
- [Nasdaq TotalView-ITCH and OUCH protocol specifications](https://www.nasdaqtrader.com/Trader.aspx?id=DPSpecs) — real binary protocol specs showing what a production market-data/order-entry feed looks like on the wire.
- [How IEX Works — IEX Exchange](https://iextrading.com/trading/) — public documentation of IEX's speed-bump design, a counterpoint to "latency minimization at all costs."
- [CME Group Market Data Platform (MDP 3.0) documentation](https://www.cmegroup.com/market-data/market-data-platform.html) — a real specification of multicast market-data distribution at production scale.
- [Real Logic Aeron on GitHub](https://github.com/real-logic/aeron) — a high-performance messaging library from the low-latency trading world, illustrating this lesson's fault-tolerance and latency principles.
