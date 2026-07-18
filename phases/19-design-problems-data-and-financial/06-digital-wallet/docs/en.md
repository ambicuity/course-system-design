# Digital Wallet

## The Problem

You're asked to design the backend for a digital wallet: a mobile-first product where a user loads money in, holds a balance, and sends it to another user in the same system almost instantly. Think of a peer-to-peer wallet inside a ride-hailing super-app, a campus meal-plan wallet, or a standalone P2P payment product. The ask sounds trivial — "subtract from Alice, add to Bob" — and that's exactly what makes it dangerous in an interview or in production. It's a distributed, financial, must-never-lose-money transaction running at a rate most CRUD systems never see, with a permanent, tamper-evident record trailing behind it.

The genuine difficulty isn't the happy path. It's what happens when a transfer touches two accounts on different shards and the second write times out after the first committed. It's what happens when a client retries a request because a mobile network dropped the response, and you must guarantee the money moves exactly once. It's what happens eighteen months later when a customer disputes a charge and support needs to reconstruct, byte for byte, why their balance is what it is — not just today's number, but the sequence of events that produced it. Traditional web services shrug off an occasional double-processed request; a wallet cannot, because every inconsistency is a customer complaint, an accounting discrepancy, or free money an attacker extracts by hammering a race condition.

This lesson is really about two things layered together: moving money correctly and fast under concurrent load, and building a system whose history is auditable enough that a regulator, an auditor, or your own on-call engineer can trust the numbers six months later. Both constraints push toward the same answer — treat every balance change as an immutable, append-only fact rather than an in-place UPDATE — the spine of everything below.

## Requirements and Scope

### Functional requirements

- Users hold a balance in one currency (single-currency here; multi-currency adds an FX layer we'll set aside).
- Users can **top up** the wallet from an external payment method — a call out to a third-party processor.
- Users can **transfer** funds wallet-to-wallet, instantly, to another user in the system.
- Users can **withdraw** funds to a linked bank account.
- Users can view their **current balance** and a **paginated transaction history**.
- The system must prevent negative balances unless explicitly configured (e.g., a merchant credit line).
- Support and auditors can reconstruct **any account's full history** and reconcile total balances against total money in/out.

### Non-functional requirements

- **Correctness over latency.** A transfer that takes 400ms and is definitely correct beats one that takes 50ms and might double-spend.
- **Durability**: once acknowledged, a transfer must survive a node crash, a rack failure, and a regional outage.
- **Idempotency**: retried client requests must never cause a double transfer.
- **Auditability**: every balance must be explainable as a deterministic fold over a permanent event log, not just "trust the current row."
- **Availability**: reads should degrade gracefully — slightly stale is fine — but writes should fail closed, never silently corrupt.

**Worked example — target scale:** a mid-size but real-feeling product: 40 million registered wallet users, 6 million monthly active, and 1.2 million who transact on a peak day (a payday-driven spike). Average 3 wallet-to-wallet transfers per active user on that peak day, plus 1 top-up and 0.3 withdrawals — used throughout the estimation section below.

### Scoping questions worth asking out loud

- Single-currency or multi-currency? (Multi-currency adds FX and a settlement layer.)
- Does the wallet ever go negative (credit/overdraft), or is it strictly prepaid?
- Closed-loop (transfers only within our user base) or does it interoperate with external bank rails?
- What's the consistency bar for a displayed balance — 2-second-stale acceptable, or must it be linearizable?
- Who's the auditor, and what does "provably correct" mean to them?
- Is there a fraud/risk engine in the critical path, and can it add synchronous latency?

## Back-of-the-Envelope

**Peak transactions per day.** 1.2M active-on-peak-day users × (3 transfers + 1 top-up + 0.3 withdrawals) = 1.2M × 4.3 ≈ 5.16 million transactions.

**Average QPS.** 5.16M / 86,400 seconds/day ≈ 60 transactions/sec average.

**Peak QPS.** Financial traffic is bursty — payday mornings and lunchtime P2P settling concentrate load. With an 8x peak-to-average ratio: 60 × 8 ≈ **480 TPS**, rounded up to 500 TPS as our design target.

**Worked example — event log storage.** Each event (`TransferInitiated`, `TopUpCompleted`, etc.) serializes to roughly 350 bytes. Each transfer produces 2 events; top-ups/withdrawals produce 1. Events/day: (3×2 + 1 + 0.3) × 1.2M ≈ 8.76 million. Bytes/day: 8.76M × 350 bytes ≈ 3.07 GB.

Over 7 years (typical retention): 3.07 GB × 365 × 7 ≈ **7.8 TB** raw. With 3x replication and 2x compression: 7.8 TB × 3 / 2 ≈ **11.7 TB** effective — telling you storage isn't the bottleneck; throughput and correctness are.

**Worked example — cache sizing.** Balance checks vastly outnumber transfers — a 20:1 ratio gives 500 × 20 = 10,000 read QPS at peak. Caching balances for ~6M active users at ~100 bytes/entry costs 600 MB — trivially cacheable, why the CQRS read model pays off immediately.

**Node-level throughput.** If a single node durably commits ~800 writes/sec, 500 TPS fits on one partition in principle — but only if transactions are independent. Two concurrent transfers touching the *same* account serialize on a lock, the constraint the deep dives address.

## High-Level Architecture

Client requests hit an API gateway, get authenticated and risk-checked, land on a wallet service that appends commands to a log, deterministic workers apply those commands to produce events, and a separate read side keeps denormalized balances for fast queries.

```mermaid
flowchart LR
    A["Mobile / web client"] --> B["API gateway"]
    B --> C["Auth & risk check"]
    C --> D["Wallet command service"]
    D --> E["Command / event log"]
    E --> F["Account state machine workers"]
    F --> G["Ledger store (event store)"]
    F --> H["Read model (balances DB / cache)"]
    D --> I["Idempotency store"]
    G --> J["Reconciliation & audit jobs"]
    H --> K["Balance API"]
```

**Client and gateway.** The client never talks to storage directly. Every write carries a client-generated idempotency key; the gateway handles auth, rate limiting, and TLS termination.

**Auth and risk check.** A fast synchronous check (velocity limits, blocklist, fraud heuristics) runs before a transfer is admitted — tens of milliseconds, since it's in the critical path.

**Wallet command service.** A thin, stateless layer that validates the request, checks the idempotency store for a duplicate, and if new, appends a **command** to a durable, ordered log partitioned by account ID.

**Command/event log.** A partitioned, append-only log (conceptually like Kafka). Partitioning by account ID guarantees all commands for an account are processed in order by a single worker, avoiding distributed locking for the common case.

**Account state machine workers.** Each partition is owned by one worker, which reads commands in order, applies business rules (sufficient balance, not frozen), and emits **events** (`Debited`, `Credited`, `Rejected`) — the actual source of truth.

**Ledger store.** The append-only sequence of events per account — your general ledger. Never mutated, only appended to.

**Read model.** A denormalized store or cache continuously updated from the event stream, answering "what is Alice's balance right now" in single-digit milliseconds without replaying history.

**Reconciliation and audit jobs.** Batch jobs periodically re-derive balances from the full history and diff them against the read model and external settlement records, catching drift early.

## Deep Dives

### Wallet-to-wallet transfers at high TPS, and why a single node can't hold your whole graph

A transfer is not one write, it's two: debit Alice, credit Bob. The naive implementation opens a transaction, updates both rows, and commits — fine until the account table lives on one node and your TPS target exceeds what a single writer can serialize.

**Worked example — per-node TPS ceiling.** Suppose the account-balance table lives on a single node sustaining 1,200 durable writes/sec (fsync dominates, not CPU). A transfer touches 2 rows, so that node supports 1,200 / 2 = 600 transfers/sec — uncomfortably close to our 500 TPS peak target, with no room for growth, hot accounts, or retries.

Assume peak TPS triples to 1,500 within two years — a single node cannot get there no matter how it's tuned. You need to **partition accounts across shards** so transfers within a shard scale roughly linearly with shard count. But the moment Alice is on shard 3 and Bob is on shard 7, "one transaction, two rows" becomes a **cross-shard distributed transaction**.

### Strawman: per-partition balances with two-phase commit across shards

The obvious next step: keep each shard strongly consistent internally, and coordinate cross-shard transfers with **two-phase commit (2PC)** — a coordinator asks both shards to "prepare" (lock the rows, verify balance), and once both say yes, tells both to "commit."

```mermaid
sequenceDiagram
    participant Co as Coordinator
    participant SA as Shard A (Alice)
    participant SB as Shard B (Bob)
    Co->>SA: Prepare debit 50
    Co->>SB: Prepare credit 50
    SA-->>Co: Vote yes, row locked
    SB-->>Co: Vote yes, row locked
    Co->>SA: Commit
    Co->>SB: Commit
    Note over Co,SB: Coordinator crashes here
    Note over SA,SB: Shard A committed, Shard B unknown
```

Walk the failure modes, because they're exactly what makes 2PC a poor fit here:

- **Coordinator crash mid-commit.** Shard A applies the commit; before reaching shard B, the coordinator dies. Shard B holds a prepared (locked) row indefinitely — the classic 2PC "in-doubt" state. Bob's account is frozen; Alice's money has left with no matching credit anywhere.
- **Network partition during prepare.** If shard B can't be reached, the coordinator aborts — but a one-way glitch where shard B actually processed the prepare leaves divergent state until reconciliation runs.
- **Lock contention under load.** Every in-flight transfer holds locks on both rows for the full round trip; a popular account becomes a serialization bottleneck as everyone queues behind that hold time.
- **Blocking, not just slow.** 2PC is *blocking* — if the coordinator is unreachable, participants cannot unilaterally commit or abort. "Wait indefinitely" isn't acceptable for money movement needing five-nines availability.

2PC isn't wrong in principle — it gives real atomicity — but it trades availability for a guarantee usually obtainable more cheaply at the application layer, which motivates the next section.

### TC/C and saga: application-level distributed transactions

Instead of holding database locks across a network round trip, model a transfer as **locally committed steps**, each independently ACID on its own shard, with a compensating action if a later step fails. Two well-known shapes are **Try-Confirm/Cancel (TC/C)** and the **saga pattern**.

**TC/C** splits each operation into three phases: **Try** (place a hold on Alice's balance without finalizing), **Confirm** (make the hold permanent), or **Cancel** (release it if a downstream step failed). Every step is a separate local transaction, so no cross-shard lock is ever held open.

**Saga** is the more general version: a chain of local transactions in which every step pairs with a **compensating transaction** that undoes it if a later step fails. Sagas can be orchestrated (a central coordinator drives each step) or choreographed (services react to prior events); orchestration is usually easier to reason about for a wallet transfer.

**Worked example — a transfer with a mid-flight failure and compensation, using TC/C:**

```mermaid
sequenceDiagram
    participant Cl as Client
    participant Or as Orchestrator
    participant SA as Shard A (Alice)
    participant SB as Shard B (Bob)
    Cl->>Or: Transfer 75 from Alice to Bob
    Or->>SA: Try: hold 75 on Alice
    SA-->>Or: Held, balance sufficient
    Or->>SB: Try: reserve credit slot for Bob
    SB-->>Or: Reservation failed, account frozen
    Or->>SA: Cancel: release hold on Alice
    SA-->>Or: Released, Alice balance restored
    Or-->>Cl: Transfer failed, funds returned
```

Compare this to the 2PC diagram: the orchestrator never holds two locks open simultaneously across a network hop. Each shard commits its own local state (the hold, then confirm or release) as an independent, single-node transaction. If Bob's shard rejects the reservation — his account was frozen for compliance review — the orchestrator issues a **compensating action** against Alice's shard, releasing her hold. The customer sees a failed transfer and an unchanged balance, without ever blocking on a distributed lock.

The cost: the system passes through **intermediate states** visible if you look (Alice's balance shows "75 held" briefly), and every step must be idempotent and every compensation safe to run even if the original never completed. That complexity is real, but bounded and testable, unlike 2PC's dependence on a coordinator that might never come back.

### The auditability gap: event sourcing, CQRS, and reproducible history

Here's a scenario that breaks designs that look fine on a whiteboard: a customer disputes a balance six months later. Support pulls up the account row and sees a number. That number, alone, proves nothing — it's just the last value an UPDATE left behind. If you mutated balances in place, you can't show *how* it came to be, or detect whether a bug inserted an extra credit somewhere in the past.

**Event sourcing** closes this gap by making the append-only event log — not the balance row — the source of truth. A **command** (`TransferRequested`) is an instruction that might be rejected; an **event** (`Debited`, `Credited`, `TransferRejected`) is an immutable fact that already happened. Current balance is a deterministic fold over event history:

```
balance(account) = sum(credited_amounts) - sum(debited_amounts)
```

```mermaid
flowchart TD
    A["Command: TransferRequested"] --> B["State machine validates"]
    B -->|"sufficient balance"| C["Event: Debited + Credited"]
    B -->|"insufficient balance"| D["Event: TransferRejected"]
    C --> E["Append to event log"]
    D --> E
    E --> F["Replay produces current balance"]
    E --> G["Replay produces audit trail"]
```

Because the state machine is **deterministic** (same command sequence always produces the same events), you can replay an account's entire history and arrive at exactly the same balance every time. An investigator doesn't ask "what does the balance column say," they ask "replay these 4,000 events and show me the running total" — a fundamentally stronger guarantee.

This is where **CQRS** earns its keep. Replaying thousands of events on every balance check would be too slow, so you maintain a separate **read model** — a table or cache keyed by account ID — updated incrementally as events land. Writes go through the command/event path; reads hit the cheap, denormalized model. If it falls behind or corrupts, rebuild it by replaying the log, since it's a disposable projection, never the source of truth.

For dispute investigation, this is the difference between "we believe the balance is correct" and "we can prove it — here is every event, in order, with a timestamp and actor."

### Hot accounts, exactly-once processing, and keeping the state machine fast

Partitioning by account ID solves the throughput problem but creates a new one: **hot accounts**. A popular merchant or payroll account can receive thousands of credits in a short window, and since all commands for one account are processed in order by one worker, that worker becomes a bottleneck regardless of sharding elsewhere.

Two mitigations, usually combined:

- **Sub-accounts (sharded counters).** Split the hot account into N sub-accounts, each independently processed, aggregating the true total only when someone queries the balance or funds move out. Crediting becomes "credit a random sub-account," parallelizing writes; reading becomes "sum N sub-accounts," cheap and infrequent.
- **Batching.** Buffer a short window (50–100ms) of commands for the same hot account and apply them as one batched transition — small added latency for a large drop in per-event commit overhead.

Separately, **exactly-once command processing** prevents duplicate transfers when a client retries after a timeout, via a client-supplied **idempotency key** (a UUID generated once per user action, never regenerated on retry):

```sql
-- conceptual dedup check before accepting a new command
SELECT result FROM idempotency_keys WHERE key = :client_key;
-- if found: return the stored result, do not reprocess
-- if not found: insert a placeholder row, process, store the result
```

That insert-then-process sequence must itself be atomic (a unique constraint on the key column), or two near-simultaneous retries can both slip through before either records a result.

On **performance**: workers keep an **in-memory** representation of each active account's balance and last-processed command ID, so applying a command is a cheap computation, not a database round trip. Durability comes from every event being written to the persisted, replicated log before acknowledging success — if a worker dies, a replacement rebuilds state by replaying the log (or a snapshot plus a short tail). Same shape as write-ahead logging, applied at the application level.

## Trade-offs

| Approach | Latency | Complexity | Consistency guarantee | Ops burden | Best fit |
|---|---|---|---|---|---|
| Single-node ACID transaction | Very low | Low | Strong (serializable) | Low | Small scale, one node holds all accounts |
| Two-phase commit across shards | High (locks held over network round trips) | Medium | Strong, but blocking on coordinator failure | High (in-doubt recovery) | Rarely worth it; better for rare, low-QPS cross-shard ops |
| Saga / TC/C | Low–medium (no held locks) | High (must design compensations) | Eventual, brief visible intermediate state | Medium | High-TPS wallet transfers, the mainstream choice |
| Event sourcing + CQRS | Low writes, very low reads (cached projection) | High (two models in sync) | Read model eventually consistent with the log | Medium–high (replay tooling) | Any system needing a real audit trail |
| Naive in-place mutation, no log | Very low | Very low | Strong for the row, zero history | Low now, very high later | Prototypes only — never for real money |

## Failure Modes and Pitfalls

- **Treating the balance column as the source of truth.** The single most common mistake: once any code path can UPDATE a balance directly instead of appending an event, the ledger and balance can silently diverge with no audit trail to explain the gap.
- **Idempotency keys scoped incorrectly.** Deriving the key from request contents instead of a client-generated token per action causes two *legitimate* back-to-back transfers to be deduplicated into one.
- **Forgetting the read model can lie.** Under load the CQRS read model can lag the event log by seconds; authorizing a debit off the stale projection can approve a transfer against money already gone.
- **Assuming compensations are free.** A saga's "Cancel" is itself a transaction that can fail. Compensations need their own retries, idempotency, and a path to manual resolution.
- **Clock assumptions across shards.** Ordering by wall-clock timestamps lets skew make a credit appear to happen "before" the debit that funded it. Use a logical sequence number instead.
- **Skipping reconciliation.** A provably correct state machine can still drift from reality if settlement records disagree. Continuous reconciliation catches incidents in hours instead of months.
- **Interview-specific pitfall.** Candidates jump to "use a distributed transaction" without explaining *why* it blocks, or to "event sourcing" without explaining command versus event — walking through a concrete failure separates a strong answer from a shallow one.

## Real-World Systems

Large payment networks and card processors have long relied on durable, ordered transaction logs plus reconciliation against external settlement files — a pattern that predates "event sourcing" as a named style and is really just double-entry bookkeeping, computerized. Double-entry accounting itself (a debit in one account, a matching credit in another) is centuries old and is the conceptual ancestor of the event-sourced ledger.

Banks and card networks at national scale generally don't attempt a single global ACID transaction per purchase; instead they rely on asynchronous settlement and clearing cycles, where *authorization* (a fast funds-available check) is decoupled in time from the final movement of money, which happens in batches — directly analogous to Try/Confirm in TC/C.

Ride-hailing and delivery platforms operating internal wallets commonly describe, in public engineering posts, a ledger-style accounting system with immutable records as the backbone for driver payouts and refunds, since the volume of adjustments makes an append-only history easier to reason about than mutable balance rows.

Blockchain systems solve a different problem (trustless consensus among distrusting parties, not internal correctness within one company), but their core structure — a cryptographically chained log from which balances are derived — is architecturally the same event-sourced idea, with a heavier consensus layer since there's no single trusted operator.

## Interview Q&A

**Q: Why not just wrap the debit and credit in one database transaction, even across shards?**
That only works within one shard. Across shards you need a blocking protocol like 2PC or a saga — the signal is explaining *why* it breaks, not just naming the alternative.

**Q: How do you guarantee a retried transfer request doesn't move money twice?**
Every write carries a client-generated idempotency key, checked and inserted atomically before processing, and retries are answered from the stored result.

**Q: What happens if a saga's compensation step itself fails?**
It gets the same durability guarantees as the forward path — retried with backoff, then escalated to manual reconciliation. Compensations must be idempotent from the start.

**Q: How do you know your current balance is actually correct?**
It's derived deterministically by replaying the event log, never trusted as a mutable field. Reconciliation jobs replay it and diff against external settlement data.

**Q: How would you handle a merchant account receiving thousands of credits per second?**
Split it into sharded sub-accounts credited in parallel and summed on read, batching incoming credits rather than serializing every one through a single worker.

**Q: Why keep balances in memory if durability matters this much?**
Durability comes from the persisted, replicated event log — the in-memory copy is a performance optimization, always rebuildable by replay.

**Q: Would you ever choose 2PC over a saga for a wallet system?**
Only for rare operations with few, controlled participants where blocking is tolerable — an internal rebalancing job, not customer-facing transfers.

**Q: How do you scope which parts need strong versus eventual consistency?**
The debit check needs strong, ordered consistency through the account's single worker. Everything downstream can be eventually consistent: a stale *display* is a UX issue, a stale *decision* is a correctness issue.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| Two-phase commit (2PC) | "The safe way to do distributed transactions" | A blocking protocol collecting prepare-votes before commit; a mid-protocol coordinator failure can leave participants holding locks indefinitely |
| Saga | "A fancy word for retry logic" | Independent local transactions, each with a compensating transaction, achieving an all-or-nothing outcome without cross-service locks |
| TC/C (Try-Confirm/Cancel) | "The same thing as a saga" | A saga variant exposing three operations — reserve, finalize, release — making the reserved intermediate state first-class and queryable |
| Event sourcing | "Just logging changes for debugging" | The event log, not current state, is the source of truth; state is a deterministic derivation of that sequence |
| CQRS | "Just using a read replica" | Separating the write model from the read model so each scales independently, with reads rebuilt from the event stream |
| Idempotency key | "A key that blocks any duplicate row" | A client-generated token per user action; retries of the *same* action return the stored prior result |
| Ledger | "Another name for the accounts table" | An append-only, immutable record of every value-affecting event, from which balances are computed |
| Hot account | "A busy account — add read replicas" | A single account whose command stream is a serialization bottleneck because writes must be ordered by one owner |
| Reconciliation | "A nightly finance report" | An automated process that re-derives system state independently and compares it to another source of truth to surface drift |
| Deterministic state machine | "Any code that processes events" | Same input commands, in order, always produce the same output events and state — a prerequisite for replay-based auditing |

## Further Reading

- [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) — the canonical explanation of storing state as a sequence of events rather than a snapshot.
- [Pat Helland — Life Beyond Distributed Transactions: An Apostate's Opinion](https://www.ics.uci.edu/~cs223/papers/cidr07p15.pdf) — a widely cited case for application-level, non-blocking transaction patterns over classic distributed ACID.
- [AWS Prescriptive Guidance — Saga Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-pattern.html) — orchestrated vs. choreographed sagas and compensating transactions.
- [Kyle Kingsbury / Jepsen — analyses of distributed transaction correctness](https://jepsen.io/analyses) — real testing of how databases and coordination protocols behave under partitions.
- [Google Cloud Spanner — TrueTime and External Consistency](https://cloud.google.com/spanner/docs/true-time-external-consistency) — how one globally distributed database solves cross-shard transactions via synchronized clocks instead of saga-style compensation.
- [Confluent — Event Sourcing and CQRS with Kafka](https://www.confluent.io/blog/event-sourcing-cqrs-stream-processing-apache-kafka-whats-connection/) — implementing the command/event log and read-model split with a real log-based system.
