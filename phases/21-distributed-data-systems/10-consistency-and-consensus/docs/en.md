# Consistency and Consensus

> The hard part of distributed systems is not delivering messages; it is agreeing on what they mean.

**Type:** Learn
**Prerequisites:** The Trouble with Distributed Systems
**Time:** ~60 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 10** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to add a "reserve this seat" button to a checkout flow, a leader-election path to a job scheduler, or a uniqueness check to a signup form — and you reach for the tool you always reach for: a replicated database, because replicas mean durability and availability. Then someone asks the question that breaks the demo: what happens if two requests race for the last seat at the same instant, hitting two different replicas during a brief network hiccup? If your database only promises eventual consistency, the honest answer is "both might win," and now you are refunding a double-booked seat and explaining to a customer why row 14 has two names on it. The pain is not theoretical. Replication makes systems fast and durable, but replicas can disagree, briefly, about what happened and in what order — and most of your application logic quietly assumes they never do.

The instinct is to reach for "just add a lock" or "just check the count first," but a lock or a counter is itself a distributed problem the moment it lives on more than one machine. A lock that can be held by two processes at once — because a lease expired mid-write, or a node paused for a long garbage-collection cycle and woke up still believing it was in charge — is worse than no lock at all, because it manufactures false confidence right up until the moment it doesn't. Every decision in this space — which consistency model to promise, which consensus protocol to run, how big a quorum to require — trades latency and availability for the guarantee that every observer agrees on the order operations happened in. Get it wrong and you don't get a crash; you get a bug that passes every test on a laptop, then corrupts data in production once every ten thousand requests, during a partition, at three in the morning.

This lesson gives you the vocabulary and the machinery to make that trade-off on purpose. You'll see what linearizability actually promises and why it's a much stronger claim than "the database is consistent," how nodes can agree on the order of events without a shared clock, and how consensus protocols such as Raft turn a pile of individually unreliable replicas into something that behaves like one dependable state machine — plus where that machinery already runs underneath infrastructure you use today.

---

## The Concept

### What Linearizability Actually Promises

**Linearizability** is a guarantee about a single piece of shared state — call it a register, a row, a key — that makes it behave as if only one copy of it existed, no matter how many replicas actually sit underneath. The test: once a write returns success to the client that issued it, every operation that starts afterward, from any client, on any replica, must see that write or something newer. There is no window where a client reads stale data just because it happened to talk to a replica that hasn't caught up, and no way to read an old value after a newer one has already been observed by someone else.

The picture people usually reach for is that every operation appears to take effect atomically at some single instant between when it was issued and when it returned — as though the whole distributed system had been secretly replaced by one obedient machine with a single copy of the data and a single queue of incoming requests.

```mermaid
sequenceDiagram
    participant A as Client A
    participant Reg as Register x
    participant B as Client B
    A->>Reg: write x = 1
    Reg-->>A: ack
    Note over A,B: the write has already returned
    B->>Reg: read x
    Reg-->>B: must return 1, never the old value
```

Notice what this diagram is *not* claiming. It says nothing about multiple keys, multiple operations bundled together, or anything about isolation between concurrent transactions. Linearizability is a recency contract on individual pieces of state, not a transaction model.

### Linearizability vs. Serializability — Different Axes Entirely

It is easy to conflate linearizability with serializability because both phrases mean roughly "things happen in order" in casual conversation, but they answer different questions. Serializability is a transaction-isolation property: the outcome of a set of concurrent, possibly multi-object transactions is *equivalent to* some sequential execution of those transactions, one after another — but it says nothing about which sequential order that is, or how it relates to real, wall-clock time. A database can be perfectly serializable while still letting a transaction that started *after* another one committed observe data from before that commit, as long as the overall result matches some valid serial ordering. **Linearizability**, in contrast, is entirely about real-time recency on single objects and says nothing about grouping multiple operations into an atomic unit.

The two properties are orthogonal enough that you can have either without the other: a system using snapshot isolation can avoid read-only anomalies yet not be linearizable, and a linearizable key-value store per key still needs a separate mechanism (multi-key transactions) for atomicity across keys. When a system offers both — every transaction serializable *and* consistent with real-time order — the combined guarantee has its own name, **strict serializability**, which is what most people actually picture when they hear "the database behaves like one machine."

### Where You Actually Need It: Locks, Elections, and Uniqueness

You don't pay for linearizability everywhere — you pay for it at the specific points where "two different nodes believe two different, contradictory things are true" turns into a correctness bug rather than a UX inconvenience. Three patterns show up constantly:

- **Locking and mutual exclusion.** If two workers can each be told they hold the same lock, you don't have a lock — you have a race condition with a comforting name. The lock service's compare-and-set or acquire operation has to be linearizable, or two workers will both proceed believing they're exclusive.
- **Leader election.** A cluster that has two nodes simultaneously convinced they're the leader is a "split brain" — both will accept writes, and reconciling their divergent histories afterward may be impossible. Whatever service decides "who is leader right now" needs a linearizable read on that fact.
- **Uniqueness constraints.** A username registration, a seat reservation, an idempotency key for a payment — anywhere you need "this value has never been claimed before," you need every node checking that constraint to see the exact same, up-to-the-moment view, or two clients can both be told "yes, that's free."

Everywhere else — a social media feed, a product catalog page, a metrics dashboard — a slightly stale read is a shrug, not an incident. Reserve linearizability for the moments where staleness becomes a correctness violation, because, as the next two sections show, it is not free.

### How Systems Actually Build a Linearizable Register

There is no magic trick that makes replicated data linearizable; every real implementation routes around the problem in one of a few ways. A single-leader setup gets you there if every read and write goes through the current leader and replication to followers is treated only as a durability mechanism, not a source of truth for reads — let a follower answer a read directly and you risk serving stale data unless it can prove it's caught up. A quorum-based approach also works, but only if read and write quorums are sized to guarantee overlap, and reads within that overlap resolve to the most recent write, not merely the most common value.

**Worked example — sizing a quorum so it's actually linearizable.** Take a cluster of **N = 5** replicas. If a write must be acknowledged by **W = 3** of them and a read must contact **R = 3**, any write quorum and any read quorum are guaranteed to share at least one replica, because `W + R = 6 > N = 5`. That shared replica has seen the latest acknowledged write, so as long as the read logic picks the newest version among the replicas it heard from — not just any answer, and not a majority vote on stale values — the read observes the latest write. Now compare a cheaper-looking configuration: **W = 2, R = 2**. Here `W + R = 4`, which is *not* greater than `N = 5`, so a write's acknowledging replicas and a read's contacted replicas can share zero nodes, and the read can silently return stale data. The arithmetic `W + R > N` is necessary but not sufficient by itself — you still need version comparison, and you still need to handle a read racing a write that hasn't finished propagating.

```mermaid
flowchart LR
    N1["Node 1"] --- W["Write quorum, W = 3"]
    N2["Node 2"] --- W
    N3["Node 3"] --- W
    N3 --- R["Read quorum, R = 3"]
    N4["Node 4"] --- R
    N5["Node 5"] --- R
    W --- Overlap["Node 3 sits in both quorums"]
    R --- Overlap
```

The most robust option in practice is to not build a bespoke linearizable register at all, but to route the operation through a system that already runs a full consensus protocol internally — ZooKeeper, etcd, Raft-backed stores — because they've solved exactly this problem as their core job, discussed later in this lesson.

### The Cost: CAP and the Latency You Pay Even Without a Partition

The **CAP / PACELC** shorthand exists because the trade-off above isn't free, and it shows up in two situations. CAP describes what happens *during* a network partition: if some nodes can't talk to others, you have exactly two options for the data on either side of the split. Refuse to serve requests on a side that can't confirm it has the latest state (favoring consistency, at the cost of availability), or keep serving requests on both sides and accept they may drift apart and need reconciling later (favoring availability, at the cost of consistency). Because partitions are a physical inevitability on any network you don't fully control, this isn't really "pick two" — partition tolerance isn't optional, so every system is effectively choosing, ahead of time, whether it becomes CP or AP once a partition happens.

```mermaid
flowchart TD
    P["Network partition detected"]
    P --> C["Reject requests on the side that cannot prove it is current"]
    P --> AV["Serve requests on both sides and accept possible divergence"]
    C --> CR["CP behavior: unavailable during the partition, never inconsistent"]
    AV --> AR["AP behavior: available during the partition, may return stale data"]
```

PACELC extends the same logic to the far more common case where there is no partition at all: even on a perfectly healthy network, a system still has to choose, on every single request, between waiting for enough replicas to agree (higher latency, stronger consistency) and answering immediately from whatever replica is closest (lower latency, weaker consistency). This is why a linearizable write to a quorum-replicated store is reliably slower than an eventually-consistent write to a single local replica — you are paying, in milliseconds, for the guarantee that nobody else can observe the old value once you've moved on.

| Model | Real-time recency guarantee | Typical latency cost | Good fit for |
|---|---|---|---|
| **Linearizability** | Every read after a write sees that write or newer, globally | Highest — usually a quorum round trip or a leader hop | Locks, leader election, uniqueness checks |
| Sequential consistency | All nodes agree on one global order, but not necessarily real-time order | Moderate | Internal coordination where relative order matters more than instant recency |
| **Causal Consistency** | Causally related operations are seen in the same order everywhere; concurrent ones may differ | Low to moderate | Comment threads, chat, collaborative editing |
| Eventual consistency | Replicas converge *eventually*, with no ordering guarantee in between | Lowest | Product catalogs, view counters, caches |

### Why Even Your CPU Isn't Linearizable

It's tempting to think this is purely a network problem, but the same tension exists inside a single multi-core machine. Modern CPU cores each keep their own cache, and the memory-consistency models hardware and compilers implement deliberately let writes from one core become visible to other cores out of order, unless the code explicitly inserts a memory barrier or an atomic instruction that forces synchronization. Two threads on two cores of the same chip, touching what looks like "one shared variable," can observe updates in different orders relative to real time — for the same underlying reason replicas can: keeping every core's cache perfectly linearizable with every other core's on every access would be too slow to be worth it for the general case. Linearizability isn't a tax invented by networks; it's a tax on *any* system, hardware or software, that keeps more than one copy of something for performance. The interesting question is never "can we avoid this cost" — it's "where is this specific guarantee worth paying for."

### Happens-Before: Ordering Without a Shared Clock

If you can't afford, or don't need, linearizability everywhere, the next best thing is knowing which events are *causally* related, without any global clock to time-stamp them. The **happens-before** relation defines a partial order using three rules: events in the same process are ordered by that process's own local sequence; sending a message happens-before its receipt; and the relation is transitive. Two events not connected by any chain of these rules are *concurrent* — neither influenced the other, so different observers may see them in different orders without anything being wrong.

This partial order is exactly what **Causal Consistency** promises to preserve: a comment must always be observed after the post it replies to, an "unfriend" must be observed after the "friend" it undoes, because those pairs are causally linked — but two unrelated posts published around the same time by different users can legitimately show up in a different order on different replicas, because neither caused the other.

### Lamport Timestamps: One Way to Get a Total Order

Happens-before only gives you a *partial* order — some pairs of events are simply incomparable. Sometimes you want a *total* order: a single sequence every node can agree on, even for events that were concurrent. A Lamport timestamp achieves this cheaply: every process keeps a counter, increments it before each local event, and attaches its current value to every message it sends; whenever a process receives a message, it sets its counter to `max(local counter, received counter) + 1`. Ties between events with the same counter value are broken deterministically, typically using process ID, which produces a strict total order over every event in the system. The construction guarantees that if A happens-before B, then A's timestamp is smaller than B's — the total order it produces is always *consistent with* causality, even though it also has to invent an arbitrary order for events that were never causally related to begin with.

**Worked example — Lamport timestamps across three processes.** Suppose P1, P2, and P3 each start with counter 0.

1. P1 does a local event, incrementing to 1.
2. P1 sends a message to P2 tagged with timestamp 1.
3. P2, independently, does its own local event before the message arrives, incrementing to 1.
4. P2 receives P1's message: it sets its counter to `max(1, 1) + 1 = 2`.
5. Meanwhile P3, never having talked to P1 or P2 at all, does a local event and reaches counter 2 purely on its own.

Now compare P2's post-receipt event (timestamp 2) with P3's independent event (timestamp 2, tie-broken to come out ahead or behind by process ID). Nothing about P3's event was caused by, or a cause of, anything on P1 or P2 — they're concurrent — yet the Lamport scheme still hands them comparable numbers and slots them into one linear sequence. That's the mechanism working as designed: it gives you *a* consistent total order, not *the* order that reflects real causality for concurrent events, because there isn't one.

### Why Timestamp Ordering Isn't Enough

This is precisely where relying on Lamport timestamps (or any similar logical clock) to enforce a real invariant goes wrong. Suppose you want a uniqueness constraint — "only one client may successfully claim this username" — and your plan is "whichever request has the lowest Lamport timestamp wins." Two clients on two different nodes, unaware of each other, can each be told their own request "wins," because at the moment either decision has to be made, neither node knows what timestamp the other's concurrent request will end up carrying — the total order is only knowable in hindsight. A logical clock can tell you, after the fact, how to sort a history you already have in full; it cannot tell you, in the moment, whether a decision you're about to commit to will still be correct once messages you haven't seen yet arrive. That gap between retrospective ordering and a prospective decision is exactly what requires something more coordinated than a counter.

### Total Order Broadcast: Agreeing on One True Sequence

The tool that closes that gap is total order broadcast, sometimes called atomic broadcast: a guarantee that every node receives every message, and all nodes receive all of those messages in the *same* order — not an order reconstructed after the fact, but one single sequence agreed on before any node acts on it. Total order broadcast is exactly as hard, and exactly as powerful, as consensus itself: agreeing, one entry at a time, on "what goes next in the log" is both a replicated log and a solution to consensus, and the construction works in reverse too. This is the real mechanism behind every practical linearizable register: replicate one ordered log via total order broadcast, have every replica apply it in the same sequence, and you get a system that behaves like one machine because every replica is running the exact same instructions.

### Two-Phase Commit: Coordinating a Single Atomic Decision

Replicating one register is one problem; committing a transaction that spans multiple independent systems — say, a payment ledger and an inventory database — is a related but different one, and it's usually solved with **Two-Phase Commit (2PC)**. A coordinator asks every participant to *prepare*: lock the relevant rows, do everything short of making the change durable and visible, and vote yes or no. If every participant votes yes, the coordinator broadcasts *commit*, and everyone finalizes. If anyone votes no, or times out, the coordinator broadcasts *abort*, and everyone rolls back.

```mermaid
sequenceDiagram
    participant Co as Coordinator
    participant P1 as Participant 1
    participant P2 as Participant 2
    Co->>P1: prepare
    Co->>P2: prepare
    P1-->>Co: vote yes, locks held
    P2-->>Co: vote yes, locks held
    Note over Co: coordinator crashes before sending the decision
    Note over P1,P2: both participants are stuck holding locks indefinitely
```

The failure mode is the entire reason this protocol has a reputation problem: once a participant has voted yes, it cannot unilaterally decide to commit or abort on its own, because it doesn't know what the other participants voted. If the coordinator dies after collecting votes but before broadcasting the decision, every "yes" voter is stuck holding its locks, unable to make progress, until the coordinator recovers and tells it what actually happened. This is the "in-doubt" state, and it's not a corner case you can engineer away — it's baked into the protocol's shape.

**Worked example — the cost of a stuck coordinator.** Say your system processes **500 transactions per second**, each briefly touching a row a 2PC transaction has locked in its prepare phase. If the coordinator crashes and takes **30 seconds** to recover, every transaction contending for those rows queues up for the duration — roughly **15,000 transactions** backed up by the time the coordinator returns, before even counting the blocked transactions that were themselves holding locks on still more work behind them.

XA (eXtended Architecture) is the widely deployed standardization of this pattern: a transaction manager coordinates 2PC across heterogeneous resource managers — a relational database here, a message queue there — through a common interface, which is how older enterprise stacks let one logical transaction touch a database and a JMS queue atomically. The tradeoff is the same one described above wearing an enterprise-software name tag: every participant pays for locks held across a network round trip, and the whole transaction is only as available as its coordinator.

### Why 2PC Is Not Consensus

It's worth being precise about why 2PC doesn't count as solving distributed consensus in the rigorous sense, because the two get conflated constantly. A real consensus protocol guarantees *termination*: as long as a majority of nodes are up and can talk to each other, the system keeps making progress, even if the current leader crashes mid-decision. 2PC guarantees no such thing — if the coordinator is gone, participants are stuck, full stop, because none of them individually has enough information to safely decide without risking a contradiction of whatever the coordinator would have said. **Paxos / Raft**-style protocols close exactly this gap: they tolerate the failure of the current leader, or any minority of nodes, and still let the surviving majority agree on a value and keep moving, by electing a new leader rather than blocking on the old one's recovery.

| | Two-Phase Commit | Consensus (Raft / Paxos / Zab) |
|---|---|---|
| Tolerates coordinator/leader crash mid-decision | No — participants block until it recovers | Yes — a new leader is elected and progress continues |
| Guarantees termination | No | Yes, given a majority of nodes reachable |
| What it agrees on | One atomic commit/abort decision across participants | A single value, or an ongoing sequence of values (a log) |
| Typical use | Cross-system atomic transactions (XA) | Replicated logs, leader election, coordination services |

### Consensus in Practice: Paxos, Raft, and Zab

Every mainstream consensus protocol solves the same underlying problem — get a set of nodes to agree on one value, or on the next entry in an ongoing log, despite crashes and message delays — and every one of them leans on majority quorums, because any two majorities out of the same set of nodes are mathematically guaranteed to overlap by at least one member. That overlap is what lets a newly elected leader learn about anything a previous leader already got agreement on, instead of silently overwriting it.

- **Paxos** is the original formal proof that this is even possible: proposers put forward values, acceptors vote, and increasing proposal numbers let the protocol recover from conflicting proposals safely. It's rigorous and correct, and also notoriously difficult to explain and implement cleanly, which is why almost nobody runs textbook single-value Paxos in production — they run "Multi-Paxos" variants tuned for repeatedly agreeing on log entries.
- **Raft** was explicitly designed to be easier to reason about while solving the same problem. One node is elected leader for a given **term**; the leader appends entries to a replicated log and only tells clients an entry is committed once a majority of followers have durably stored it; if the leader disappears, followers time out and hold a new election for the next term.
- **Zab** (ZooKeeper Atomic Broadcast) is the leader-based replication protocol underneath ZooKeeper itself — same family of ideas, tuned specifically for broadcasting the sequence of operations applied to ZooKeeper's own data tree in one agreed order.

```mermaid
flowchart LR
    F["Follower"] -->|"election timeout fires"| C["Candidate"]
    C -->|"wins majority of votes"| L["Leader"]
    C -->|"sees a leader from a higher term"| F
    C -->|"split vote, times out again"| C
    L -->|"discovers a higher term"| F
```

**Worked example — split votes in Raft leader election.** Take a 5-node cluster where each follower picks a random election timeout between **150ms and 300ms** before becoming a candidate and requesting votes; randomization exists precisely so followers don't all time out at once. If two followers pick close-enough timeouts that both become candidates before either wins a majority, votes split — say node B gets 2, node D gets 2, and the fifth vote arrives too late to matter — and neither reaches the required majority of 3. Both candidates then time out again on a fresh random interval and re-run the election; the wide randomized range makes a second collision unlikely, which is why Raft clusters converge quickly in practice despite the algorithm technically allowing repeated split votes. That same 5-node cluster tolerates the loss of **2 nodes** (`floor((5-1)/2)`) before it can no longer form a majority — the direct, purchasable trade-off of N=5 over N=3 or N=7.

### Epochs, Quorums, and Fencing Tokens

Every one of these protocols needs a monotonically increasing **epoch** or **term** stamped on each leader, so any node can immediately recognize a message from a stale, previous leader and ignore it — this is what stops a node that paused for a long garbage-collection cycle, then woke up still believing it's in charge, from corrupting state: its messages carry an old epoch, and everyone else has moved on. Pairing that epoch with majority quorums guarantees a new leader's quorum always overlaps whatever quorum acknowledged the last committed entry, so nothing agreed upon can silently vanish across a leadership change.

The same idea, scaled down, fixes the "zombie former leader" problem raised earlier: a **fencing token** is a number that increases every time a lock or lease is granted, handed to whichever client currently holds it, and checked by the resource being protected. A paused former leader that wakes up and writes with an old, smaller token gets rejected outright, even though it's fully convinced it's still valid — the check doesn't depend on the leader behaving correctly, only on the token being monotonic and enforced downstream.

### ZooKeeper, etcd, and the Membership-Service Pattern

Given how easy this machinery is to get subtly wrong, most teams don't implement Raft or Paxos themselves — they route coordination through a small dedicated cluster that already has, and treat it as infrastructure. ZooKeeper, etcd, and similar systems package consensus behind a simple key-value or hierarchical-node API, plus higher-level recipes built on top.

| Need | How the coordination service provides it |
|---|---|
| Leader election | Nodes race to atomically create an ephemeral entry; whoever succeeds is leader until its session expires |
| Distributed locking | Same primitive as leader election, typically paired with a fencing token so stale holders can't act after expiry |
| Configuration storage | A small tree of values that every node reads, with watches that notify readers the instant something changes |
| Service discovery / membership | Nodes register themselves with a heartbeat; anyone can query who's currently alive, with the same guarantee no two nodes disagree about who's a live member |

Kubernetes stores its entire cluster state in etcd for exactly this reason — every controller needs one agreed-upon view of what exists, and etcd's Raft core is what makes "agreed-upon" actually true. Kafka's original controller election ran on ZooKeeper's Zab-backed primitives before Kafka moved to its own embedded Raft-based (KRaft) consensus, to avoid running a second consensus system alongside the one already replicating its data. The pattern repeats everywhere: don't build leader election or a uniqueness check on top of a plain replicated database — hand that narrow job to a system whose entire purpose is solving consensus correctly, and let the rest of your application stay unaware of how much machinery that took.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Linearizability** | Single-key real-time order | A register behaves as if there is a single copy: once a write returns, every subsequent read sees it. |
| **Causal Consistency** | Cause before effect | Operations that are causally related (e.g. a post and its comment) are seen in order by all nodes; concurrent ops can be ordered arbitrarily. |
| **Two-Phase Commit (2PC)** | Coordinator commit | A blocking commit protocol that, despite its name, is *not* a distributed-consensus algorithm in the strict sense. |
| **Paxos / Raft** | Real consensus | Quorum-based protocols that agree on a value (or a sequence) under failures; Paxos is the canonical proof, Raft the practical implementation. |
| **CAP / PACELC** | Pick two | CAP: under a network partition, choose consistency or availability. PACELC: even without partitions, there is a latency vs. consistency trade-off. |

---

## Exercises

**Easy:** Show why 'read-your-writes' is weaker than linearizability but stronger than eventual consistency. Give a counterexample to each direction.

**Medium:** Walk through a Raft leader election: 3 nodes, leader dies, a follower times out, becomes candidate, requests votes, becomes leader. When could split-vote happen?

**Hard:** Build a tiny linearizable register on top of a non-linearizable one using leases. What happens when the lease expires during a write?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
