# Payment System

## The Problem

You're asked to design the payment backbone for an e-commerce marketplace: a buyer clicks "Pay $84.50," and moments later the order is confirmed, the seller's balance goes up, and a card network somewhere has agreed to move real money. On the surface this looks like "call a payment API and update a database row." In practice it's one of the least forgiving systems you'll build, because the thing you're moving isn't a document — it's money, and every unit of it must be accounted for exactly once, forever, atop unreliable networks, third-party services you don't control, and humans who dispute charges eighteen months later.

The genuine difficulty isn't the happy path — charging a card when everything works is a few lines against a PSP's SDK. The difficulty is the long tail: the card network times out after your service already told the customer "payment successful," a settlement webhook arrives twice, a retry from a flaky client creates a duplicate charge, or your database commits the order but the message that credits the merchant's payout never sends because the process crashed between the two writes. None of this is exotic; it happens daily at any scale, and skipping the design work means either overcharging customers or undercounting merchant balances — two different but equally serious flavors of financial exposure.

The second genuinely hard part is that you almost never own the money-moving primitive itself. You integrate with a payment service provider (PSP) — a card acquirer, wallet network, or bank rail — and that PSP has its own retry semantics, its own webhook guarantees (usually "at least once," never "exactly once"), and its own eventual-consistency window between "authorized" and "settled." Your system has to be a reliable, auditable intermediary between an unreliable network and an accounting requirement that every cent balances.

## Requirements and Scope

**Functional requirements**

- A buyer can pay for an order using a card or stored payment method (pay-in).
- A merchant can receive payouts from settled order proceeds, minus platform fees and refunds (pay-out).
- The system supports full and partial refunds against a completed payment.
- Every payment has an auditable status: `created → authorized → captured → settled → (refunded | disputed)`.
- Finance and support can look up any payment's full history and see why it's in its current state.
- The platform can reconcile its internal ledger against the PSP's settlement report on a daily cadence.

**Non-functional requirements** — with concrete numbers you'd defend in a review:

- **Correctness over latency.** A payment call may take up to 3 seconds end-to-end (PSP round trip included); customers tolerate a spinner far better than a double charge.
- **No duplicate charges under retry**: idempotent at every hop, with a hard ceiling of 1 duplicate per 10 million attempts (basically "never, and if it happens it's a page-1 incident").
- **Durability**: once authorized, a payment must never be silently lost, even on a mid-request crash. Assume five years of record retention.
- **Availability**: 99.95% for pay-in (~4.4 hours/year downtime) — high, but not stock-exchange five-nines, since a safely-failing outage is tolerable.
- **Throughput**: 3,000 orders/minute at peak (~8x an average day).
- **Reconciliation SLA**: any ledger/settlement mismatch flagged within 24 hours.

**Scoping questions worth asking out loud** (signals seniority — you're bounding an infinite problem):

- Single merchant checkout, or a marketplace with split payouts?
- One PSP for v1, or multi-PSP for redundancy?
- Strictly PSP integration, or is card processing itself somehow in scope (assume the former)?
- What currencies/regions — does that imply FX risk?
- What's the refund/dispute policy — first-class state transitions?
- Synchronous "succeeded" response required, or async confirmation with a "pending" order acceptable?

## Back-of-the-Envelope

**Worked example: peak QPS.**
3,000 orders/minute at peak → 50 orders/second. Each order touches the payment path roughly 4 times (create intent, PSP authorize, capture webhook, ledger write): 50 × 4 = 200 req/s sustained. Add a 5% retry rate: ≈210 req/s. Provision the tier at 3-4x for headroom → **~800 req/s**, comfortably within a modest fleet of stateless app servers.

**Worked example: storage growth.**
Assume 5 million orders/month. Each payment record is roughly 1 KB, and each payment generates 3 ledger entries at ~300 bytes each. Monthly: 5,000,000 × 1.9 KB ≈ 9.5 GB/month. Over 5 years: 9.5 GB × 60 ≈ **570 GB** of transactional data — trivial for a single well-indexed relational cluster once older partitions move to cold storage.

**Worked example: webhook and reconciliation load.**
PSP webhooks arrive 2-3 per payment; at 50 orders/sec that's ~125 deliveries/sec at peak. The daily settlement job processes 5,000,000 / 30 ≈ 167,000 rows/day; at 5,000 rows/sec that's a 33-second batch — reconciliation is a throughput problem solved by batching, not a latency problem competing with the hot path.

These numbers matter less for precision than the exercise: this is a correctness-and-durability-first, moderate-throughput system, which is why synchronous double-entry writes and strong ledger consistency are affordable here.

## High-Level Architecture

A payment platform for pay-in and pay-out is a thin, careful orchestration layer sitting between your commerce system, a durable ledger, and one or more external PSPs.

```mermaid
flowchart LR
  A["Checkout client"] --> B["API gateway"]
  B --> C["Order service"]
  C --> D["Payment service"]
  D --> E["Payment executor"]
  E --> F["PSP (card acquirer)"]
  F -.webhook.-> G["Webhook receiver"]
  G --> D
  D --> H["Ledger (double-entry)"]
  D --> I["Wallet / balance store"]
  D --> J["Payout service"]
  J --> F
  H --> K["Reconciliation job"]
  K --> L["PSP settlement file"]
```

**Order service** owns the cart and order lifecycle; it never talks to the PSP directly — it asks the payment service to collect money for an order.

**Payment service** is the system of record for payment intents: it tracks idempotency keys, records state transitions, and is the only component allowed to write to the ledger.

**Payment executor** isolates PSP-specific quirks (SDKs, retry semantics, webhook formats), so a second PSP can later be added behind the same interface.

**Webhook receiver** is a PSP-facing endpoint that verifies signatures, deduplicates by event ID, and forwards validated events as internal state-transition commands.

**Ledger** is an append-only, double-entry store — the source of truth for who owns how much money. Everything else is a read-optimized projection of it.

**Wallet/balance store** is a materialized, fast-read cache of current balance per account, always reconcilable back to the ledger.

**Payout service** batches settled merchant balances and initiates outbound transfers, following the same idempotency and ledger discipline as pay-in.

**Reconciliation job** runs on a schedule against the PSP's settlement file, comparing it to the ledger and raising adjustment entries for mismatches.

Trust flows one direction: nothing outside the payment service writes payment state directly, and nothing inside it trusts an external signal without idempotency and verification.

## Deep Dives

### Scope, and the payment flow end to end

The single most important scoping decision here is: you are not building a card processor. That means holding PANs, talking to card networks directly, and taking on full PCI-DSS Level 1 compliance — audits, network segmentation, quarterly scans. No product team should build this from scratch; you integrate with a PSP and consume its tokenization, hosted-checkout, and settlement APIs. What you *are* building is the orchestration around that: the order-to-payment state machine, the ledger, retry/idempotency logic, reconciliation, and payout — the interesting 90% of both the interview question and the real engineering effort.

A single checkout touches several internal hops before money has actually moved, and each hop is a place a duplicate or lost update can creep in if you're not deliberate.

```mermaid
sequenceDiagram
  participant U as Buyer
  participant O as Order service
  participant P as Payment service
  participant E as Payment executor
  participant S as PSP
  U->>O: Place order (amount 84.50)
  O->>P: Create payment intent (idempotency key K1)
  P->>P: Persist intent as created
  P->>E: Authorize charge (idempotency key K1)
  E->>S: Charge request (idempotency key K1)
  S-->>E: Authorized (psp_ref R1)
  E-->>P: Authorized, psp_ref R1
  P->>P: Update intent to authorized
  S-->>P: Webhook: captured, psp_ref R1
  P->>P: Update intent to captured
  P->>P: Write ledger entries (debit buyer, credit merchant, credit fee)
  P-->>O: Payment captured
  O-->>U: Order confirmed
```

The intent is persisted *before* the PSP is ever called — that ordering matters. A crash after persisting `created` but before the PSP call completes is recoverable: a recovery job retries with the same idempotency key, or queries the PSP for the outcome. Reverse the order and a crash between "PSP charged the card" and "we wrote that down" leaves money moved with no record of it — the worst failure mode.

### Why money demands exactly-once effect, and how idempotency keys deliver it

Network calls are inherently "at most once" or "at least once," never "exactly once," and payments care enormously which one you get. A client that times out has no way to know if the charge went through, so it retries — and if that retry creates a second charge, you've taken money you weren't owed. The fix isn't "make the network reliable" (you can't); it's making every hop **idempotent**: the same request submitted twice produces the same effect once.

The mechanism is an idempotency key — a client-generated unique token on a mutating request. The receiving service persists "I have seen key K1, here was its result" before doing anything externally visible, and on a repeat with the same key returns the stored result instead of re-executing the side effect.

**Worked example: a retry that must not double-charge.**

1. Client sends `POST /payments` with `idempotency_key = "order-88213-attempt"`, amount $84.50; service inserts a key row (`in_progress`) atomically with the intent, then calls the PSP.
2. The PSP authorizes, returns `psp_ref = R1`, but the response is lost to a network blip.
3. The client times out and retries with the *same* key.
4. The service finds the key already `completed` with `psp_ref = R1` and returns the cached response — never calling the PSP again.
5. Result: one charge, two client requests, dedup entirely at the idempotency table.

The subtlety: the key check and reservation must be *transactional* with the state they protect, or two concurrent retries both see "no row" and both call the PSP:

```sql
BEGIN;
INSERT INTO idempotency_keys (key, status) VALUES ('order-88213-attempt', 'in_progress');
INSERT INTO payment_intents (id, order_id, amount, status, idem_key)
VALUES (gen_uuid(), 88213, 84.50, 'created', 'order-88213-attempt');
COMMIT; -- unique constraint on `key` makes a concurrent duplicate insert fail fast
```

Every hop from client to order service to payment service to executor to PSP needs its own key, since each has its own retry boundary.

### The ledger as the accounting spine

"Update a balance column" is the wrong data model — a mutable balance can't explain *why* it's the value it is, can't be audited, and can't be replayed if a bug surfaces months later. The fix, borrowed from centuries-old accounting practice, is **double-entry bookkeeping**: every event is recorded as debits and credits across accounts that must always sum to zero.

For a single $84.50 checkout with a $2.50 platform fee, the ledger entries look like:

| account | debit | credit |
|---|---|---|
| customer_receivable (buyer owes) | 84.50 | |
| merchant_payable (owed to merchant) | | 82.00 |
| platform_fee_revenue | | 2.50 |

That set sums to zero and is immutable once written — you never edit a ledger row. A later refund writes *new* reversing entries; you never touch the original transaction. Any account's balance is just the sum of its entries, so "why is this balance what it is" is answerable by reading history, not trusting a mutable counter.

```mermaid
flowchart TD
  A["Charge event $84.50"] --> B["Debit: customer_receivable 84.50"]
  A --> C["Credit: merchant_payable 82.00"]
  A --> D["Credit: platform_fee_revenue 2.50"]
  E["Refund event $20.00"] --> F["Credit: customer_receivable 20.00"]
  E --> G["Debit: merchant_payable 20.00"]
```

The wallet/balance store you show to a merchant dashboard is a materialized view — `SUM(credits) - SUM(debits)` per account, cached and updated on write for read speed, but always reconcilable back to the ledger. If the cached balance and the ledger sum ever disagree, the ledger wins; the cache gets rebuilt.

### PSP integration and reconciliation against settlement files

Three mechanisms make up a real PSP integration. **Hosted payment page**: the raw card number never touches your servers — it goes browser-to-PSP via an iframe or redirect, and the PSP hands back an opaque token, keeping your PCI scope down to "SAQ-A" instead of a full Level 1 audit. **Webhook verification**: the PSP calls your receiver to report state changes; verify the signature (HMAC with a shared secret) before trusting anything — an unauthenticated endpoint invites someone to forge a "captured" event and ship free goods. **Polling fallback**: webhooks are at-least-once but not guaranteed within any bounded time, so a background job polls the PSP's status API for any intent stuck in `authorized` past a threshold.

```python
def handle_webhook(raw_body, signature_header, psp_secret):
    if not verify_hmac(raw_body, signature_header, psp_secret):
        raise InvalidSignature()  # reject, do not process
    event = parse(raw_body)
    if already_processed(event.event_id):
        return  # dedup: webhooks are at-least-once delivery
    apply_state_transition(event.payment_ref, event.type)
    mark_processed(event.event_id)
```

Your ledger reflects what your system believes happened; the PSP's settlement file reflects what actually cleared, and the two can disagree from webhook gaps, rounding, or bugs. Reconciliation compares them line by line and treats any mismatch as a first-class event.

**Worked example: a reconciliation mismatch.** The July 16 settlement file shows a captured $84.50 payment for `psp_ref R1`; your ledger agrees — clean match. Separately, the file shows a $12.00 chargeback fee against `psp_ref R2` that your ledger never recorded because no webhook arrived. The job doesn't edit the original R2 entries; it writes a *new* adjustment — debit `chargeback_expense` $12.00, credit `merchant_payable` $12.00 (the $12 leaves the merchant's payable balance and lands as a recognized expense) — dated to the discovery date, referencing the settlement line, and alerts finance to confirm. Debiting the expense account is what actually books the $12 loss to the P&L; crediting `merchant_payable` is the offsetting liability-side leg, so the entry both explains the loss and moves real balance, rather than netting to nothing. The audit trail stays intact and the ledger now reflects what really happened.

### Failure handling, saga consistency, and security

Not every failure is recoverable by a retry. Transient failures (PSP 5xx, timeout) go into a **retry queue** with exponential backoff and a capped attempt count, re-using the same key. Exhausted retries move to a **dead-letter queue** rather than being dropped. Dead-lettered payments trigger **manual review**: an operator with audited tooling inspects the PSP's actual state and resolves the intent by hand — a deliberate human-in-the-loop step, since guessing wrong is worse than a delay.

```mermaid
flowchart LR
  A["Charge attempt"] -->|"5xx / timeout"| B["Retry queue (backoff)"]
  B -->|"exhausted"| C["Dead-letter queue"]
  C --> D["Manual review"]
  D --> E["Resolved: apply / reverse"]
  A -->|"success"| F["Captured"]
```

A checkout touches at least three separate stores — order, payment intent, ledger — often owned by different services, so no single ACID transaction spans them. Two-phase commit is the textbook answer but a poor fit: it needs all participants voting simultaneously, holds locks for the coordinator round-trip (untenable with an external PSP), and a coordinator crash mid-protocol can block everyone indefinitely. The **saga pattern** fits better: each step commits locally and publishes an event; a failed later step triggers a **compensating action** instead of a distributed rollback. Order created → authorized → captured → ledger written is a forward saga; if capture fails after authorization, the compensation is "void the authorization," a real PSP operation — acceptable because every intermediate state is legitimate and visible, not a torn write. The cost: every step needs a compensation, and customers briefly see a pending order.

The cheapest way to be secure is to never possess sensitive data: hosted fields keep raw PANs off your servers, dropping you from PCI-DSS Level 1 to SAQ-A. Stored metadata (tokens, last-4, PSP references) gets envelope encryption at rest and audit logging. Webhooks authenticate via signature, never by source IP — allowlists are trivially bypassed.

The single most useful dashboard metric is **payment success rate** — captured over attempted, broken down by PSP and error code. A silent drop (97% to 89%) usually signals PSP-side degradation or a bad deploy before any ticket is filed. Pair it with **reconciliation mismatch count** and **webhook processing lag** as the other two vitals worth paging on.

## Trade-offs

| Approach | Latency | Complexity | Cost | Consistency | Ops burden |
|---|---|---|---|---|---|
| Sync PSP call, block for response | Low (~300-800ms) | Low | Low | Strong, immediate | Low, but fragile to PSP latency spikes |
| Async: intent + webhook confirm | Higher (order shows "pending") | Medium | Low | Eventual, needs polling fallback | Medium — must handle missing webhooks |
| 2PC across order/payment/ledger | Coordinator round trip | High | Medium | Strong, but blocks on availability | High — new SPOF, PSP can't participate |
| Saga with compensations | Comparable to async | Medium-High | Low-Medium | Eventual, explicit compensation per step | Medium — needs a compensation per action |
| Single PSP | N/A | Low | Lower (volume discounts) | N/A | Low, but PSP outage = full outage |
| Multi-PSP with routing/failover | Slight routing overhead | High | Higher | N/A | High — multiple settlement formats |

## Failure Modes and Pitfalls

- **Checking an idempotency key without reserving it transactionally.** If the check and the state write aren't atomic, concurrent retries both slip through and double-charge.
- **Treating a webhook as guaranteed, single delivery.** A handler without event-ID dedup double-applies state transitions.
- **Calling the PSP before persisting your own intent record.** A crash between "card charged" and "we wrote that down" is unrecoverable without a reconciliation pass.
- **Editing ledger rows instead of appending reversing entries.** Any mutable "fix" to history destroys the audit trail.
- **Letting the wallet cache silently drift from the ledger.** Without a periodic balance-vs-ledger check, small bugs compound into unexplainable numbers.
- **No dead-letter path.** Retrying forever or silently dropping both lose or stall a financial event.
- **Skipping the polling fallback** because "webhooks are reliable enough." The rare miss is exactly what you're protecting against, and it's guaranteed to happen at scale.
- **In interviews:** jumping straight to "use 2PC" without acknowledging a PSP can't join your transaction coordinator signals you haven't operated a real payments system.

## Real-World Systems

Stripe's public API docs describe idempotency keys as a first-class concept — any `POST` that creates a charge or transfer accepts an `Idempotency-Key` header, and Stripe's infrastructure stores the first response against that key so retries get the identical result. It's the same pattern built here, exposed as an API contract.

PayPal and other large processors have written about running settlement reconciliation as a batch pipeline distinct from the real-time authorization path, because the two optimize for different things: authorization for sub-second response, reconciliation for completeness over a 24-hour window.

Square, which handles card-present, card-not-present, and payouts together, has spoken publicly about ledger-style accounting as the backbone for reconciling multiple tender types into one merchant balance — double-entry isn't academic, it's how sources stay auditable against a single truth.

Card networks and issuing banks operate on a T+1 or T+2 settlement cycle in many markets: authorization is near-instant, but fund movement lags by a day or more — precisely why a ledger needs distinct `authorized` and `settled` states, since money hasn't moved when the customer sees "payment successful."

## Interview Q&A

**Q: Why can't you just use a database transaction across the order, payment, and ledger tables?**
Only viable if all three live in the same database — but the PSP call is an HTTP request to a third party, not something a local transaction can wrap. Once a participant is external, you need a saga with compensations instead.

**Q: What happens if the webhook that confirms a capture never arrives?**
The payment sits in `authorized`. A background poller checks any intent stuck past a threshold against the PSP's status API and updates state from that authoritative source, closing the gap without an indefinite wait.

**Q: How do you prevent a refund from being applied twice?**
The same mechanism as charges: the refund request carries an idempotency key, reserved transactionally before calling the PSP, so a retried request returns the cached result rather than issuing a second refund.

**Q: Why double-entry accounting instead of a simple balance column per account?**
A mutable balance can't explain its own history and is unrecoverable if a bug silently corrupts it. Double-entry gives an append-only, replayable log where balance is always derivable and history is reconstructable.

**Q: How would you scale this to 50x the throughput?**
Ledger writes are most sensitive to contention; shard by account or merchant ID so hot accounts don't serialize. The PSP call is usually the real bottleneck since it's rate-limited by the provider — at that point you need a second PSP behind a routing layer, not more infrastructure of your own.

**Q: What's the risk of skipping PCI scope minimization and building your own card capture form?**
Full PCI-DSS Level 1 obligations for no product benefit over the PSP's hosted fields, and a card-data breach becomes an existential liability rather than a contained incident.

**Q: How do you handle a chargeback in this model?**
Treat it as a new event type, not a mutation of the original payment: it generates reversing ledger entries dated to the discovery, and typically freezes further payout of the disputed amount until resolved.

**Q: Why not just retry payment calls indefinitely instead of building a dead-letter queue?**
Indefinite retry either wastes resources on a permanently-failing call or eventually succeeds at an unexpected time, confusing reconciliation. A bounded retry count with a dead-letter path gives a deterministic, auditable resolution instead.

## Glossary

| Term | Common misconception | Precise definition |
|---|---|---|
| PSP (payment service provider) | "Just an API that charges cards" | A regulated intermediary handling tokenization, network interchange, and compliance so you don't hold raw card data |
| Idempotency key | "A UUID for logging" | A client-supplied token that, reserved transactionally with a mutation, guarantees repeated requests produce one effect, not one response |
| Authorization | "The payment is done" | A hold confirming funds exist and are available; money has not yet settled between banks |
| Capture | "Same as authorization" | The merchant's confirmation to actually collect previously authorized funds, which may happen later or not at all |
| Settlement | "Instant, same as capture" | The actual movement of funds between banks, often T+1 or T+2 days after capture |
| Double-entry ledger | "A fancy transaction log" | An accounting model where every event writes balanced debit/credit entries, making balances derivable and history immutable |
| Saga pattern | "Just a distributed transaction" | Local transactions each with a defined compensating action, replacing atomicity with eventual consistency plus explicit rollback |
| Webhook | "A reliable real-time callback" | An at-least-once, best-effort HTTP callback that can be delayed, duplicated, or dropped entirely |
| Reconciliation | "A cron job that logs errors" | Line-by-line comparison of internal records against an external source of truth, producing adjustment entries for mismatches |
| Dead-letter queue | "Where failed messages die" | A durable holding area for messages that exhausted retries, ensuring no financial event is silently discarded |
| PCI-DSS scope | "One compliance checkbox" | The systems and processes that touch cardholder data, determining audit burden — minimized by never storing raw card numbers yourself |

## Further Reading

- [Stripe: Idempotent Requests](https://stripe.com/docs/api/idempotent_requests) — the canonical public API documentation for how idempotency keys work in a real production payment system.
- [Stripe Engineering Blog](https://stripe.com/blog/engineering) — ongoing posts on reliability, API design, and infrastructure from a company whose entire product is payment orchestration.
- [microservices.io: Saga Pattern](https://microservices.io/patterns/data/saga.html) — Chris Richardson's reference writeup on the saga pattern as an alternative to distributed transactions across service boundaries, tracing back to the original Garcia-Molina and Salem 1987 paper that coined the term.
- [PCI Security Standards Council: PCI DSS Documents](https://www.pcisecuritystandards.org/document_library/) — the actual compliance standard referenced when discussing PCI scope minimization.
- [AWS Architecture Blog: Idempotency and retries in distributed systems](https://aws.amazon.com/builders-library/) — the Amazon Builders' Library has practical writeups on idempotency, retries, and dead-letter handling applicable directly to payment pipelines.
- [Double-entry bookkeeping (Wikipedia)](https://en.wikipedia.org/wiki/Double-entry_bookkeeping) — solid background on the centuries-old accounting model that underlies every serious ledger design.
