# The Trouble with Distributed Systems

> The network is not the problem. The network is *the* problem.

**Type:** Learn
**Prerequisites:** Replication, Transactions
**Time:** ~55 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 9** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to ship a leader-election system, a distributed lock, or a replicated queue, and every unit test passes. Then it goes to production, where the network occasionally drops a packet, a garbage collector occasionally stalls a JVM for four seconds, and two servers' clocks occasionally disagree by four hundred milliseconds. Your code was written as if none of that could happen. It assumed messages arrive, or fail cleanly with an exception. It assumed "now" means the same thing on every machine. It assumed a node that hasn't heard back within your timeout is actually dead, rather than just slow. Every one of those assumptions is false in general, and the failure modes that result — split-brain leaders, lost writes, double-charged customers, "impossible" data corruption that only happens once a quarter — are exactly the ones that are hardest to reproduce, hardest to explain to your team, and hardest to fix after the fact.

The uncomfortable truth is that a single machine gives you a mostly deterministic world: a function either returns or the whole process crashes, and you can usually tell which happened. A distributed system gives you neither guarantee. A remote call can succeed, fail, or — the case nobody's error handling accounts for — never resolve at all, leaving you unable to tell whether the other side did the work or not. If you design as though "no response yet" and "definitely failed" are the same thing, you will eventually build a system that duplicates work, or one that loses it, and you won't know which until a customer tells you.

This lesson is about building the mental model that keeps you from getting burned by these failure modes. It won't teach you a library that makes the network reliable — no such library exists — but it will teach you to reason precisely about what a distributed system can and cannot know, so that the protocols you design (leases, locks, quorums, consensus) survive contact with real hardware instead of failing in the one way your demo never covered.

---

## The Concept

### Partial Failures and Why Distributed Systems Refuse to Be Deterministic

The single biggest mental shift required to build distributed systems well is this: failure is partial, not total, and it is nondeterministic. On one computer, a program either runs correctly or it crashes — the operating system tells you so unambiguously, or the process simply disappears and everything downstream disappears with it. There is no state where "half your function executed and the rest is stuck in limbo, and you'll find out after an unpredictable delay." Single-machine software gets a clean binary world for free: exceptions, segfaults, exit codes, all built around failure being total and detectable.

Distributed systems don't get that for free. When you send a request to another machine, there are at least three outcomes, not two: it succeeds and you get a response, it fails and you get an error, or — the dangerous one — you get nothing at all, for an unknown amount of time, and you cannot distinguish "the remote node is slow" from "it crashed" from "the response was sent but lost on the way back." This third case is what makes distributed programming fundamentally different: some parts of the system can be working fine while other parts have failed, and the healthy parts cannot always tell which state they're in.

```mermaid
flowchart TD
    A["Client sends write request"] --> B["Request crosses the network"]
    B --> C{"Did the server receive it"}
    C -->|"Yes, and it wrote the data"| D["Response is sent back"]
    C -->|"Yes, but it crashed mid write"| E["No response is sent"]
    C -->|"No, packet was dropped"| E
    D --> F{"Does the response arrive"}
    F -->|"Yes"| G["Client knows the write succeeded"]
    F -->|"No, response is lost"| H["Client sees a timeout"]
    E --> H
    H --> I["Client cannot tell if the write happened"]
```

Notice the last box: two very different events — "the write happened, but I never heard back" and "the write never happened" — collapse onto the same observable symptom, a timeout. This is the root of almost every hard bug you'll hit building on a distributed system, and it's why naive retry logic ("if it times out, resend it") turns single writes into duplicates, and why naive assume-it-worked logic turns crashes into silent data loss. The rest of this lesson answers one question: given that you can't always tell what happened, how do you build software that behaves correctly anyway?

### The Network Will Lie to You

Treat the network as adversarial, because operationally it behaves that way even without anyone attacking it. An **Unreliable Network** is the default assumption for any protocol you design, not an edge case handled later. Packets get dropped by switches under load, delayed by queueing at a congested router, duplicated when a lower layer retransmits something that already arrived, and reordered along different physical paths. None of this is exotic — it's ordinary IP behavior, TCP included, since TCP only guarantees in-order delivery over an established connection, saying nothing about how long that takes, and can't save you from a connection that hangs because the far end is alive but stuck.

The dangerous failure mode isn't a connection refused outright — it's the request that goes quiet. It could still be in flight, could have arrived and be executing, could have already finished with the response lost on the way back, or the path could be broken entirely. From the sender's side, all of those look identical: silence.

Because you cannot wait forever, every distributed system uses timeouts to convert "no answer yet" into an actionable decision. But a timeout is a guess, not a fact. Set it too short and you'll declare healthy, merely slow, nodes dead — triggering failovers and duplicate work under exactly the congestion that caused the timeout, making things worse. Set it too long and a genuinely dead node keeps the system waiting, holding locks or blocking a replacement.

The two useful reference points here are the synchronous and asynchronous network. A synchronous network has a hard upper bound on delay — like an old telephone circuit reserved end to end, where latency is fixed once connected. An asynchronous network makes no such promise: a packet might arrive in a millisecond or a minute, because queueing at any hop can stretch delivery arbitrarily under load. The public internet, and most data-center networks under real traffic, behave far closer to asynchronous than synchronous — precisely why timeouts are estimates, not certainties.

```mermaid
sequenceDiagram
    participant Client
    participant Network
    participant Server
    Client->>Network: "Send write request"
    Network->>Server: "Deliver after queueing delay"
    Server->>Server: "Process and commit write"
    Server->>Network: "Send acknowledgement"
    Note over Network: "Congestion drops the ack"
    Client->>Client: "Timeout fires, no ack received"
    Client->>Network: "Retry the same write"
    Network->>Server: "Deliver retry"
    Server->>Server: "Write already applied, apply again"
    Note over Client,Server: "Client cannot tell this was a duplicate"
```

**Worked example: choosing a timeout from latency percentiles.** Suppose you've measured round-trip times to a downstream service: p50 is 40 ms, p95 is 220 ms, p99 is 900 ms, and p999 is 4.5 seconds, driven by GC pauses and queueing spikes. Set your timeout at 250 ms to "cover the p95," and you'll time out roughly 1 in 20 healthy requests — at 10,000 requests per second, that's 500 unnecessary retries a second, adding load to a system already showing tail congestion. Set it at 1 second and you cover the p99 but still misclassify 1 in 100 healthy-but-slow requests as dead; covering the p999 means waiting 4.5 seconds before declaring failure, safer for correctness but brutal for latency. There is no value that is simply "correct" — the right answer depends on whether the operation is idempotent and how heavy-tailed your distribution is, which is why production systems increasingly use adaptive timeouts, a rolling multiple of the observed p99, rather than a hardcoded constant.

Congestion itself deserves a mental model. Every hop a packet takes is a finite queue, and delay grows nonlinearly as utilization approaches 100%: a queue at 70% utilization might add a few milliseconds, the same queue at 95% can add hundreds. That's why tail latency degrades far faster than average latency under load, and why backpressure — congestion control, load shedding, admission control — exists: it's cheaper to reject requests early than let every queue in the path fill and slow everything down.

### Clocks: Two Kinds, Both Untrustworthy

Every distributed system eventually needs to answer questions like "which of these two writes happened first?" or "has this lease expired yet?" — and both tempt you to reach for a clock. Clocks earn that trust on a single machine, where hardware and OS keep a locally consistent notion of time. Across machines, that trust is misplaced, because **Unreliable Clocks** are the norm, and there are two fundamentally different kinds of clock hiding behind the single word "time."

A **time-of-day clock** answers "what is the wall-clock time right now" — a Unix-style timestamp, synchronized against external servers so it roughly agrees with everyone else's notion of "now." Critically, it can jump: if found out of sync, the OS or NTP daemon can step it forward or backward, sometimes by seconds, breaking any code that assumes later calls always return larger values.

A **monotonic clock**, by contrast, answers a narrower question: "how much time has elapsed since some arbitrary reference point." It only moves forward, and it's what you should reach for whenever measuring a duration or timeout — never a time-of-day clock, since a backward jump can make a duration come out negative. The catch is that monotonic values are meaningless across machines, since they share no reference point: monotonic clocks measure "how long" on one machine; they say nothing about "who happened first" across machines.

| Clock type | Answers | Can jump backward | Comparable across machines | Use it for |
|---|---|---|---|---|
| Time-of-day clock | "What time is it right now" | Yes, via NTP correction or manual step | Only approximately, within sync error | Human-facing timestamps, rough ordering |
| Monotonic clock | "How much time has elapsed" | No, guaranteed non-decreasing | No, arbitrary per-machine origin | Measuring durations, timeouts, deadlines |

Even clocks synchronized by NTP (Network Time Protocol) are not exact. NTP periodically compares a machine's clock against a reference server and nudges it into alignment, but between corrections, ordinary crystal-oscillator drift pulls the clock away from true time — commonly tens of parts per million, tiny until you do the arithmetic.

**Worked example: quantifying clock drift.** A typical quartz oscillator drifts about 20 microseconds per second (20 ppm). If an NTP client synchronizes only once every 30 minutes (1,800 seconds), accumulated drift before the next correction is 1,800 × 20 microseconds = 36,000 microseconds, or 36 ms; two machines drifting in opposite directions could disagree by up to 72 ms right before their next sync. Imagine a database that timestamps writes with wall-clock time and resolves conflicts by "last write wins": two writes issued 50 ms apart in real time could be recorded in the *wrong* order, silently discarding the actually-later write — a direct arithmetic consequence of ordinary, non-buggy clock behavior, not a rare edge case.

Because a single number can't honestly represent "now" across a fleet of drifting machines, some systems expose a **clock confidence interval** instead: rather than claiming "the time is exactly 14:03:07.123," the API returns a range, such as [14:03:07.110, 14:03:07.136], the bounds within which true time is known to fall. Google's Spanner is the well-known production example, exposed through an API commonly called TrueTime: it commits to an interval and — crucially — waits out its width before treating a transaction's timestamp as safe for global ordering. That deliberate wait converts an honestly-uncertain clock into a source of correctness, at the cost of latency, and works only because the interval width is bounded by tightly engineered atomic-clock and GPS hardware rather than best-effort NTP.

```mermaid
flowchart LR
    A["Machine A local clock reading"] --> B["True time is somewhere in an uncertainty interval"]
    C["Machine B local clock reading"] --> B
    B --> D{"Do the two intervals overlap"}
    D -->|"Yes"| E["Ordering between the two events is unknown, must wait"]
    D -->|"No"| F["Earlier interval definitely happened first"]
```

The lesson generalizes past Spanner: whenever tempted to order two events by comparing timestamps from different machines, ask whether you actually have a bound on clock error, and whether it's small enough for your correctness requirement. If you don't have that bound, you don't have ordering — you have a guess that will usually be right and will occasionally, silently, corrupt your data.

### When the Process Itself Goes Missing

Even with an instantaneous network and synchronized clocks, distributed systems would still be hard, because the process running your code is not guaranteed to run continuously. A thread can be paused by its runtime or host for an amount of time you did not schedule and cannot bound in advance.

The most common cause is garbage collection. Managed-runtime languages periodically stop application threads to reclaim memory, and while most collections are a few milliseconds, a "stop-the-world" full collection on a large heap can pause a process for seconds — during which it does not crash, close its sockets, or release any locks, but simply executes nothing. To every other node, a GC-paused process looks identical to a slow or overloaded one; nothing distinguishes "busy" from "stopped by the runtime."

The same phenomenon shows up outside managed runtimes: a hypervisor can suspend a VM for live migration while the guest OS has no way to know time has passed; a container can be scheduled off a CPU under contention; a laptop closing its lid can suspend a process tree for hours. Each time, the paused process wakes up believing zero time has elapsed, while every other node has moved on and may have already reassigned whatever role or lock it held.

```mermaid
sequenceDiagram
    participant Leader
    participant LockService
    participant NewLeader
    Leader->>LockService: "Acquire leadership lease for 10 seconds"
    LockService-->>Leader: "Lease granted, expires at T plus 10"
    Note over Leader: "Garbage collection pause begins"
    Note over LockService: "Lease expires, Leader has not renewed it"
    LockService->>NewLeader: "Grant leadership lease to new node"
    NewLeader->>NewLeader: "Begin writing as the leader"
    Note over Leader: "Garbage collection pause ends, Leader resumes"
    Leader->>Leader: "Believes it is still the leader"
    Leader->>LockService: "Write data using expired lease"
```

That last arrow is the failure mode you must design against: a node paused past its lease expiry wakes up and, with no way to know time has passed, keeps acting on stale authority. If storage simply accepts any write from anyone claiming leadership, you get two leaders writing at once — the split-brain scenario leader-election protocols exist to prevent. The fix isn't shorter GC pauses (you can reduce, never eliminate them) — it's designing storage so a stale leader's writes are provably rejected. That's the job of a fencing token, covered below.

### Response Time Guarantees and Real-Time Systems

The pause problem is an instance of a broader question: does your platform guarantee an upper bound on how long a piece of work takes? Most server software runs on best-effort scheduling — optimized for average throughput, not worst-case latency — and can starve your process of CPU time unpredictably. A hard real-time system, the kind found in avionics or industrial control, takes the opposite trade: it sacrifices throughput for a certified bound on worst-case response time, requiring dedicated runtimes and hardware that don't fit shared, commodity infrastructure.

The takeaway isn't "go build real-time software," which is the wrong trade for internet-scale systems — it's that any response-time bound you rely on (a timeout, a lease, a retry interval) is a statistical estimate tuned from observed latency, not a physical guarantee, and your protocol should be designed so a violation of it produces a safe, recoverable outcome rather than silent corruption.

### Knowledge, Truth, and Lies: How Distributed Systems Decide What's Real

Once you accept that networks lie about delivery, clocks lie about time, and processes lie about how continuously they've run, a deeper question follows: in a system where no node can fully trust its own perception, how does anything become true? The resolution underlies essentially all of consensus theory: **Knowledge, Truth, Lies** — no individual node's local view is authoritative; truth is *defined* as whatever a majority of nodes agree on, not whatever any one node, however confident, believes. This is why quorum systems require a strict majority rather than "however many nodes are reachable": a majority is the smallest group size guaranteeing any two majorities overlap in at least one node, preventing two contradictory decisions from being ratified independently by disjoint groups.

**Worked example: why quorums require a majority.** Take a cluster of 5 nodes. A quorum size of 3 guarantees any two groups of 3 chosen from the 5 must share a common node — you cannot pick two disjoint groups of 3 from a set of 5, since 3 + 3 = 6 exceeds 5. That shared node prevents two groups from each believing they hold a valid quorum and deciding independently. Contrast a quorum size of 2: you *can* pick disjoint groups {1,2} and {3,4}, both proceeding under the illusion of quorum — two independently "confirmed" outcomes that contradict each other. That's why quorum sizes are majorities: it's an overlap guarantee, not a convention.

A sharper related question: how does a node prove it is *still* allowed to act as leader, given everything above about pauses and clocks? A node believing it holds a lock is not the same as a node *actually* holding one, and any protocol that conflates the two is unsafe. The elegant fix is the **fencing token**: every time a lock or lease is granted, the coordinating service hands out a monotonically increasing number with it, and every downstream system accepting gated writes must reject any write carrying a token lower than the highest one it has already seen.

```mermaid
sequenceDiagram
    participant OldLeader
    participant NewLeader
    participant Storage
    OldLeader->>Storage: "Write with fencing token 33"
    Storage-->>OldLeader: "Accepted, highest token is now 33"
    Note over OldLeader: "Long pause, lease silently expires"
    NewLeader->>Storage: "Acquire lock, issued fencing token 34"
    NewLeader->>Storage: "Write with fencing token 34"
    Storage-->>NewLeader: "Accepted, highest token is now 34"
    Note over OldLeader: "Pause ends, OldLeader still believes it is leader"
    OldLeader->>Storage: "Write with stale fencing token 33"
    Storage-->>OldLeader: "Rejected, 33 is less than 34"
```

**Worked example: sketching the fencing-token protocol.** A lock service hands out tokens as a simple incrementing counter: the first acquisition gets token 1, the next gets token 2, and so on — numbers never repeat or decrease. Every write to storage must include its token. Storage keeps one piece of state, `highest_token_seen`, initialized to 0: if an incoming token is lower, reject the write outright, regardless of whether the client "thinks" it's the leader; otherwise accept it and update the counter. This single comparison makes the split-brain scenario above harmless: the paused old leader's write, carrying token 33, arrives after the new leader's write carrying token 34 has already raised the counter to 34, so it's rejected, even though the old leader has no way of knowing it should have stopped.

```sql
-- Storage layer's write-acceptance check, expressed as intent
UPDATE storage_state
SET value = :new_value, highest_token_seen = :incoming_token
WHERE :incoming_token > highest_token_seen;
-- If zero rows are affected, the write is stale and must be rejected.
```

A **Byzantine Fault** sits at a different, more severe point on the spectrum. Everything so far assumes a node, when it acts, acts honestly — it might be slow, paused, or silent, but never deliberately lies to different peers. A Byzantine fault drops that assumption entirely: a faulty node might claim a write it never made, or actively subvert the protocol. Tolerating this requires substantially more redundancy and cryptographic verification — the regime where blockchain consensus and safety-critical avionics live — and it's expensive enough that most cloud infrastructure doesn't defend against it: a corrupted disk or buggy driver is treated as an ordinary crash fault, since the organization operating the hardware is presumed not to be lying to itself. Byzantine tolerance costs meaningfully more redundancy than crash tolerance for the same guarantee — to survive f faulty nodes, the cluster needs to grow from 2f + 1 nodes to 3f + 1, roughly 50% more machines standing by — and building it in when it isn't needed is pure waste.

| Fault model | What a faulty node can do | Typical redundancy needed | Common in |
|---|---|---|---|
| Crash-stop | Stops entirely and never sends another message | n = 2f + 1 to tolerate f faults | Most cloud databases, consensus systems like Raft |
| Crash-recovery | Stops, but may later restart and resume with prior persisted state | n = 2f + 1, plus durable state on disk | Same as above, when disk persistence is assumed |
| Byzantine | Sends arbitrary, contradictory, or malicious messages | n = 3f + 1 to tolerate f faults | Blockchains, safety-critical or adversarial environments |

### System Models: Naming the Assumptions You're Making

Every claim a distributed algorithm makes — "this protocol tolerates any minority of node failures," "this consensus algorithm always terminates" — is only true under an explicit set of assumptions about timing and failure behavior, collectively called a system model. Naming your model precisely tells you whether a correctness proof you're relying on actually applies to the hardware you're deploying on.

On the timing axis there are three standard models. A **synchronous** model assumes known, bounded limits on network delay, clock drift, and pause length — the friendliest and least realistic assumption for commodity cloud infrastructure. An **asynchronous** model makes the opposite, most pessimistic assumption: no bound on delay or pause length at all, safest to design for but so pessimistic that some problems (like guaranteeing consensus terminates) become provably unsolvable under it. A **partially synchronous** model splits the difference in the way that best matches real infrastructure: the system behaves asynchronously in general but is assumed synchronous most of the time, or eventually — close to how real networks and clocks actually behave.

On the failure axis there are the fault models from the table above: **crash-stop** (a failed node is gone for good), **crash-recovery** (a failed node may restart with prior disk state intact — realistic for most databases, since disks survive reboots even when RAM doesn't), and Byzantine (a failed node may behave arbitrarily). Combine a timing model with a fault model and you get a checkable system model — "partially synchronous, crash-recovery" is what most production consensus systems like Raft and Paxos are proven against, and it's not a coincidence that it's the closest realistic match to commodity infrastructure.

This is why the famous impossibility results in distributed computing (most notably the FLP result, which you'll formalize in the exercises) are so easy to misapply without tracking the model: FLP says deterministic consensus cannot be *guaranteed* to terminate in a purely asynchronous model with even one faulty process, but says nothing about the partially synchronous model real systems run under — why real consensus systems work in production, relying on timeouts and leader leases to make progress while remaining *safe* (never disagreeing) even when those timing assumptions are temporarily violated. Keeping "safety" (nothing bad ever happens) and "liveness" (something good eventually happens) as separate properties, each checked against a named model, is the habit that separates a protocol you can trust from one that merely passed its tests.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Unreliable Network** | Dropped packets | Packets can be delayed, dropped, duplicated, or reordered; the model assumes asynchrony and timeouts. |
| **Unreliable Clocks** | Time lies | Monotonic clocks measure durations; wall clocks measure instants — but only roughly, due to NTP skew, leap seconds, and pauses. |
| **Byzantine Fault** | Malicious node | A failure where a node acts arbitrarily — including adversarially; not the focus of typical cloud systems but essential in consensus proofs. |
| **Fencing Token** | Cut the power | A monotonically increasing token issued by a lock service to ensure stale lock holders cannot write — Monit's solution to the 'pause and resume' problem. |
| **Knowledge, Truth, Lies** | Distributed reasoning | Only a majority of nodes can agree on a fact; a single node is never 'the source of truth' for the system as a whole. |

---

## Exercises

**Easy:** Describe a real system where clock skew between two servers caused a wrong answer. How would monotonic clocks have helped?

**Medium:** Implement a fencing-token-based lock: a storage client must include a higher token on every write or the storage refuses. Sketch the protocol and a failure case.

**Hard:** Argue why 'consensus is impossible with one faulty process out of two' using the FLP result. Where in your system design would you feel that impossibility?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
