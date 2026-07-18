# Transactions

> Transactions are the single most over-sold and under-understood feature in databases.

**Type:** Learn
**Prerequisites:** Sharding (Partitioning)
**Time:** ~60 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 8** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to ship a feature that debits one account and credits another. Two HTTP requests hit your API at the same instant, both reading the same row, both computing a new balance from a stale value, both writing it back. One update vanishes. Nobody logged an error. Nobody threw an exception. The money is just gone, and you find out three weeks later when finance reconciles the books and the numbers don't add up.

This is the ordinary condition of concurrent systems, not an edge case. Every database that serves more than one client at a time has to decide what happens when two operations touch the same data at overlapping moments, and that decision is invisible until it isn't — until the one Tuesday afternoon when traffic spikes, two requests interleave in exactly the wrong order, and a customer notices their balance is wrong before you do. The gap between "the database has transactions" and "your application is actually protected from concurrency bugs" is enormous, and most engineers only discover how large it is after an incident.

The trap is that vendors let you believe a single word — "ACID" — settles the question. It does not. Every mainstream database ships several isolation levels, defaults to one of the weaker ones for performance reasons, and leaves you to figure out which anomalies are still possible at that default. If you don't know what a dirty write is, what write skew looks like, or why snapshot isolation is not the same thing as serializability, you will pick the wrong tool for a job that actually needed strong guarantees, and you will find out in production.

---

## The Concept

### What ACID Actually Promises

**ACID** is a marketing term as much as an engineering one — Atomicity, Consistency, Isolation, Durability — coined to give database vendors a crisp four-letter badge to put on a data sheet. The trouble is that each letter hides a decision, and different databases resolve those decisions differently while still printing "ACID-compliant" on the box.

**Atomicity** does not mean "indivisible" in the physics sense. It means abortability: a transaction that touches five rows either commits all five changes or none of them, even if the process crashes partway through, even if the fourth write hits a constraint violation. Without atomicity, a crash mid-transaction leaves you with partial writes and no way to know which ones landed. The mechanism underneath is almost always a write-ahead log: intended changes are durably recorded before they are applied, so a partially-applied transaction can be rolled forward to completion or rolled back to nothing during crash recovery.

**Consistency** is the odd one out: unlike the other three, it is not something the database can enforce on its own. It is a property of your application's invariants — account balances never go negative, every order line references a real product — that the database merely helps you maintain via atomicity, isolation, and constraints. Treat the "C" as filler that makes the acronym pronounceable, not as a guarantee you can point to.

**Isolation** is where almost all of the interesting engineering lives, and where most of this lesson's time goes: what does a transaction get to see while other transactions are concurrently in flight? Full isolation, run every transaction as if it were the only one in the universe, is expensive. So real databases sell you weaker levels and let you trade correctness for throughput — a trade you need to make with your eyes open.

**Durability** means that once a transaction is acknowledged as committed, it survives a crash. In a single-node database that typically means fsync-ing the write-ahead log to disk before returning success to the client. In a replicated or distributed system it usually means the write has been acknowledged by a quorum of replicas — durability for a single disk is a much weaker property than durability for a fleet, because a single disk can fail entirely.

Around 2009, as document stores and wide-column databases proliferated, a competing acronym showed up in conference talks: **BASE** — Basically Available, Soft state, Eventually consistent. It is worth naming for what it is: a rhetorical device, not a specification. There is no BASE test suite, no formal definition of "basically available" that two vendors agree on. It functioned as a way for a new generation of databases to say "we are not ACID, and that's a feature" without having to specify exactly what guarantees you were giving up. Treat any vendor claim built entirely on one of these two acronyms with suspicion — ask instead which isolation level is the default, and which anomalies survive it.

### Single-Object Writes vs Multi-Object Transactions

Almost every database, even ones that market themselves as having no transactions at all, gives you atomicity and isolation for a single write to a single row or document. If you `PUT` a 20KB JSON document, the storage engine is not going to interleave that write with another writer's write and hand you a document that's half old bytes and half new bytes. That single-object guarantee is table stakes; it's usually implemented with a per-row or per-page lock and doesn't require anything you'd recognize as "a transaction" from the application's point of view.

The problem starts when your business logic needs more than one object to change together. Moving money between two accounts is two row updates. Adding an order line and decrementing inventory is two table writes. Denormalizing a value into a second collection so a read doesn't need a join is a write to two documents that must never be observed half-done. None of that is covered by single-object atomicity. This is the actual reason multi-object transactions exist: not because a single write needs help, but because your invariants span more than one row, and you need a boundary the database will either fully apply or fully discard.

This matters enormously for sharded and partitioned architectures. A transaction that only touches data on one partition is comparatively cheap — the partition's own lock manager and log handle it. A transaction spanning multiple partitions, or multiple separate databases, needs cross-node coordination, and that's a fundamentally more expensive and more fragile problem, which is why so many systems quietly narrow "transaction" to mean "single-partition transaction" and make you handle cross-partition consistency yourself.

### Read Committed: The Universal Floor

Read committed is the isolation level almost every database defaults to, because it eliminates the two most embarrassing anomalies at relatively low cost.

The first anomaly it kills is the **dirty read**: seeing a value that another transaction wrote but has not yet committed. Without this guarantee, transaction B could read a row that transaction A is mid-way through updating, act on that not-yet-real value, and then watch A roll back — B has now made a decision based on data that officially never existed.

The second, more damaging anomaly it kills is the **dirty write**: overwriting a value that another uncommitted transaction has also written, with no ordering guarantee about whose write ultimately survives. Dirty writes are how you get a car sale recorded to one buyer and invoiced to another, because two updates to two different rows that were supposed to move together got interleaved by two different transactions.

Read committed is implemented cheaply: row-level locks held only until commit prevent dirty writes, and for dirty reads, the database simply remembers the last committed value of a row and hands that to readers instead of any uncommitted value sitting in a writer's buffer. No long-held read locks are needed, so readers don't block writers and vice versa.

What read committed does *not* protect you from is a value changing between two reads inside the *same* transaction. If you read a bank balance twice in one transaction and someone else commits an update in between, you'll see two different values in what feels like a single logical operation. For reports, dashboards, and backups, that's a real problem, and it's the reason the next isolation level exists.

### Snapshot Isolation and MVCC

**Snapshot isolation** gives every transaction a consistent, point-in-time view of the entire database as of the moment it started, and holds that view steady no matter what other transactions commit while it runs. A backup job, a multi-step report, or a long-running analytical query can run against data that looks frozen, even while the live system keeps taking writes underneath it.

The mechanism that makes this affordable is **MVCC** — multi-version concurrency control. Instead of overwriting a row in place, the database keeps multiple versions of it, each tagged with the transaction ID (or timestamp) that created it. A read picks the newest version that was already committed before its own transaction began, and simply ignores newer versions written by transactions that started later or haven't committed yet. Old versions are garbage-collected once no active transaction could possibly still need them.

```mermaid
flowchart LR
    Row["Row X on disk"] --> V1["Version created by Tx 100 balance 500"]
    V1 --> V2["Version created by Tx 104 balance 420"]
    V2 --> V3["Version created by Tx 109 balance 380"]
    T1["Tx 102 snapshot"] -.sees.-> V1
    T2["Tx 106 snapshot"] -.sees.-> V2
    T3["Tx 111 snapshot"] -.sees.-> V3
```

MVCC is why snapshot isolation is so much cheaper than it sounds: a reader looking at an old version never has to wait on a writer, and a writer creating a new version never blocks a reader, because a reader simply looks at an older version instead of contending for a lock on the current one. The cost is storage and bookkeeping — every update creates a new version, and the system needs a reliable way to decide when an old version is no longer visible to anyone and can be reclaimed.

### Preventing Lost Updates

A **lost update** happens when two transactions each do a read-modify-write cycle on the same value, and the second write silently clobbers the first without ever having seen it. `UPDATE counters SET value = value + 1` run twice concurrently, where both reads happen before either write, produces one increment instead of two — and nothing in the transaction's return value tells you this happened.

**Worked example: the lost increment.** A page-view counter starts at `value = 100`. Two application servers both handle a hit at nearly the same moment:

1. Server A reads `value = 100`.
2. Server B reads `value = 100` (A hasn't written yet).
3. Server A computes `101` and writes it.
4. Server B computes `101` (from its stale read of 100) and writes it.

Final value: `101`. Correct value: `102`. One pageview vanished, and every step above returned success. This is the shape of nearly every "the count is wrong and nobody knows why" bug report.

Databases give you four different tools to prevent this, in increasing order of generality:

- **Atomic operations**: push the read-modify-write into a single database-side operation, like `UPDATE counters SET value = value + 1`, so there's no gap between read and write for another transaction to land in. This is the cheapest fix and should be your default whenever the update logic is simple enough to express as one statement.
- **Explicit locking**: when the update logic is too complex for one atomic statement, have the transaction take a row lock at read time — `SELECT ... FOR UPDATE` — so a concurrent transaction trying to read-modify-write the same row blocks until the first one commits.
- **Compare-and-set**: read a value along with its version (or the value itself), then write conditioned on that version not having changed — `UPDATE accounts SET balance = 450 WHERE id = 7 AND balance = 500`. If the row moved between your read and your write, the `WHERE` clause matches zero rows, the update affects nothing, and your application code checks the affected-row count and retries.
- **Automatic detection**: let the database's concurrency control notice, at commit time, that two concurrent transactions performed conflicting read-modify-writes, and abort one of them outright. This is what serializable snapshot isolation gives you for free, covered later in this lesson — it turns a silent bug into a loud, retryable transaction failure.

| Technique | Where the fix lives | Retry needed? | Handles complex logic? |
|---|---|---|---|
| Atomic operation | Single SQL statement | No | No — one statement only |
| Explicit locking | Application, via `FOR UPDATE` | No (blocks instead) | Yes |
| Compare-and-set | Application, conditional `WHERE` | Yes, on mismatch | Yes |
| Automatic detection (SSI) | Database concurrency control | Yes, on abort | Yes |

### Write Skew and Phantoms

Snapshot isolation stops one anomaly (non-repeatable reads) but opens the door to a subtler one: **write skew**. Two transactions each read an overlapping set of rows, each checks that some precondition holds, and each writes to a *different* row based on that check — so neither transaction technically overwrote the other's write, and no lost-update detector fires, yet the combination of both commits violates an invariant that held before either transaction ran.

The textbook illustration is a hospital on-call rotation. The rule is: at least one doctor must always be on call. Two doctors, both currently on call, both feel sick at the same moment and both decide to go off call.

```mermaid
sequenceDiagram
    participant DrA as "Doctor A transaction"
    participant DB as "on_call table"
    participant DrB as "Doctor B transaction"
    DrA->>DB: "read count of on-call doctors = 2"
    DrB->>DB: "read count of on-call doctors = 2"
    DrA->>DrA: "check 2 greater than 1, safe to go off call"
    DrB->>DrB: "check 2 greater than 1, safe to go off call"
    DrA->>DB: "commit: set Dr A off call"
    DrB->>DB: "commit: set Dr B off call"
    Note over DB: "Zero doctors on call — invariant broken, no conflict detected"
```

**Worked example: the on-call schema under two isolation levels.** Suppose the check-then-act query is `SELECT COUNT(*) FROM doctors WHERE shift_id = 5 AND on_call = true`, followed by `UPDATE doctors SET on_call = false WHERE id = :self`. Under plain snapshot isolation, both transactions read the same snapshot (count = 2), both see the precondition satisfied, both commit, and the row each writer touched is different — so there's no overlapping-write conflict to detect. The bug ships silently. Under serializable snapshot isolation, the database tracks that Dr A's transaction *read* a set of rows that Dr B's transaction subsequently *wrote to* (via the `UPDATE ... WHERE on_call = true` predicate touching the same set), recognizes that as a serialization conflict, and aborts one of the two transactions at commit time with an explicit, retryable error.

A closely related anomaly is the **phantom**: a transaction's `WHERE` clause would have matched a row that didn't exist yet when the transaction started, but does exist by the time it commits — or the reverse, a row it counted on existing gets deleted out from under it. Booking the last seat on a flight, allocating a username, and the doctors example above are all phantom-shaped: the conflict is on the *absence* or *presence* of rows matching a search condition, not on a specific row's current value, so a row-level lock has nothing to attach to.

One practical mitigation, when your database can't give you real serializability, is **materializing conflicts**: turn an implicit constraint (at least one doctor on call) into an explicit row you can lock. For the on-call example, that might mean creating one row per shift slot up front, so "going off call" becomes a row-level update or delete against a physical row that a `FOR UPDATE` lock can actually contend on — trading a clean schema for a lockable one. It works, but it's an admission that your isolation level can't express the invariant on its own, and it's usually a sign you should reach for a database that offers true serializability instead.

### Serializability: Making the Weak Levels Unnecessary

Everything above — read committed, snapshot isolation, the four lost-update fixes, materializing conflicts — is a patch applied per-anomaly, and you have to know every anomaly exists to patch it. **Serializability** sidesteps that entirely: it guarantees that the result of running your transactions concurrently is equivalent to *some* possible order of running them one at a time, full stop, no anomaly list required. There are three practical ways to get there.

**Actual serial execution** is the simplest to reason about: run all transactions single-threaded, one at a time, on one core, and the "concurrency" problem disappears because there is no concurrency. This sounds like giving up on performance, but modern hardware makes it viable for a surprising range of workloads: RAM is now large enough to hold entire working sets, so the traditional bottleneck (disk I/O stalling a transaction while other transactions wait) mostly vanishes. The catch is that every transaction must be short — no waiting on user input mid-transaction, no network round-trips inside the transaction boundary. The standard way to enforce that is **stored procedures**: the whole transaction is submitted as a single call with all its inputs up front, executes in one uninterrupted burst on the single serial thread, and returns. This scales by partitioning: if a transaction only needs data from one partition, that partition can run its own serial execution thread independently of every other partition, and only cross-partition transactions have to pay a coordination tax.

**Two-phase locking (2PL)** is the traditional pessimistic approach: every reader takes a shared lock, every writer takes an exclusive lock, shared and exclusive locks conflict with each other, and — the part people forget — no transaction releases any lock until it finishes entirely (the "two phases" are acquire, then release-all-at-commit). This is strictly stronger than the read-time locking trick from the lost-update section, because it also solves the phantom problem: a lock on one row does nothing to stop a new row being inserted that matches your `WHERE` clause. The fix is a **predicate lock** — lock the *condition*, not a set of rows, so any insert, update, or delete that would match that condition has to wait. True predicate locks are costly to evaluate on every write, so real databases approximate them with **index-range locks**: lock an index range (or the whole index, for unindexed predicates) guaranteed to cover every row the predicate could match, trading some false-positive contention for a check that's cheap on every write.

```mermaid
flowchart TD
    Start["Transaction begins"] --> Read["Acquire shared lock to read row"]
    Read --> Write["Acquire exclusive lock to write row"]
    Write --> Predicate["Acquire index-range lock for WHERE clause"]
    Predicate --> Hold["Hold all locks until commit or abort"]
    Hold --> Release["Release all locks atomically at commit"]
    Predicate -.conflict.-> Wait["Another transaction blocks and waits"]
    Wait --> Deadlock["Possible deadlock — one transaction aborted and retried"]
```

2PL's honest downside is throughput under contention: a hot row serializes every transaction that touches it, lock waits cascade into deadlocks, and deadlock detection itself has to abort and retry one side of every cycle it finds. It's a pessimistic strategy — it assumes conflicts are common enough that you should prevent them before they happen.

**Serializable snapshot isolation (SSI)** flips that assumption. It's an optimistic scheme built on top of the snapshot isolation infrastructure you already have: transactions run against their MVCC snapshot exactly like before, taking no locks for reads and no locks for the predicate checks that would have needed a predicate lock under 2PL. The database instead tracks, cheaply, which rows and which index ranges each transaction read and which rows each transaction wrote. At commit time, it checks whether any concurrently-committing transaction wrote something that transaction's earlier reads depended on — the doctors-on-call pattern from before is exactly this check. If a conflict is found, one of the two transactions is aborted and the client is told to retry; if not, both commit, and neither one ever waited on a lock.

SSI's bet pays off specifically when contention is low-to-moderate: most transactions never conflict, so most transactions never pay a locking cost, and you get the throughput of snapshot isolation with the correctness guarantee of full serializability. It loses that bet under heavy contention on the same small set of rows, where the abort-and-retry rate under SSI can exceed the wait-and-proceed cost that 2PL would have paid — so "optimistic" is not automatically "faster," it depends on how often your specific workload actually collides.

```mermaid
flowchart TD
    Q{"How much do transactions conflict on the same rows"} -->|"Rarely, mostly single partition"| Serial["Actual serial execution via stored procedures"]
    Q -->|"Rarely, cross-partition reads and writes"| SSI["Serializable snapshot isolation"]
    Q -->|"Frequently, hot rows and heavy writers"| TPL["Two-phase locking with index-range locks"]
    Serial --> Note1["Best throughput but transactions must be short"]
    SSI --> Note2["No blocking but retries rise with contention"]
    TPL --> Note3["Predictable but hot rows serialize everyone"]
```

**Worked example: sizing the abort rate.** A checkout service runs 500 transactions per second, each reading a cart and decrementing one row in a shared inventory table for the item purchased. Under SSI, a conflict only happens if two concurrent transactions touch the *same* inventory row inside their overlapping lifetime. With 10,000 distinct items and roughly uniform purchases, a 50ms transaction window holds about 500 × 0.05 = 25 concurrent transactions spread across 10,000 items — expected collisions on the order of `25² / (2 × 10,000) ≈ 0.03`, so roughly a 3% chance of any abort in that window. SSI handles that workload well. Now run the same math for a flash sale where all 500 transactions per second compete for 10 doorbuster items instead of 10,000: expected collisions jump past 30, meaning most transactions abort at least once. Past that point, 2PL's predictable queuing — or materializing the doorbuster stock as lockable rows under actual serial execution — will outperform SSI's retry storm.

### Beyond One Node: Two-Phase Commit

Everything above assumes your transaction lives on one database, or at least one partition with its own lock manager and log. The moment a transaction needs to atomically commit across two separate systems — two databases, or a database and a message queue — you need a protocol that gets every participant to agree on commit or abort together, because "commit on three out of four systems and abort on the fourth" is exactly the atomicity violation ACID was supposed to rule out.

**Two-phase commit (2PC)** is the classic answer: a coordinator asks every participant to *prepare* — do the work, write it durably, but don't make it visible yet — and reply yes or no. Only once every participant has replied yes does the coordinator send *commit* to all of them; a single no, or a timeout, and it sends *abort* to all of them instead. The dangerous edge case is a coordinator crash after collecting every "yes" vote but before telling participants to commit: those participants are now contractually bound to commit if asked, but don't know the outcome, so they must hold their locks and block — sometimes for minutes — until the coordinator recovers and tells them what happened. That blocking window is 2PC's most-cited operational hazard, and it's why many systems avoid distributed transactions in favor of single-partition transactions plus asynchronous, idempotent follow-up steps.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **ACID** | Atomicity etc. | Atomicity, Consistency, Isolation, Durability — the four guarantees a 'real' transaction is supposed to give you. |
| **Weak Isolation Levels** | Read phenomena | Read uncommitted, read committed, repeatable read, snapshot isolation — each progressively stricter, each progressively more expensive. |
| **Write Skew / Phantom** | Subtle bugs | Concurrent transactions each see a consistent snapshot but together produce an inconsistent state — the canonical snapshot-isolation pitfall. |
| **Serializable Snapshot Isolation (SSI)** | Best of both | An optimistic concurrency scheme that gives true serializability while still using snapshots — the modern default for serious OLTP. |
| **Two-Phase Commit (2PC)** | Atomic across nodes | A coordinator-driven protocol that atomically commits across multiple systems; blocks on coordinator failure — a known footgun. |

---

## Exercises

**Easy:** Under 'read committed', can a row's value appear to go backward in a single transaction? Explain with a counter example.

**Medium:** Design a doctor-on-call schema where write skew can fire a non-doctor. Show the serialization failure under SSI vs the silent bug under snapshot isolation.

**Hard:** Sketch a 2PC commit across two databases and a message broker. What happens if the coordinator crashes after the prepare phase? What is the recovery procedure?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
