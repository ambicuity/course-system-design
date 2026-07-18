# Doing the Right Thing

> You will design a system that watches everyone. The question is not *whether* — it is *how*.

**Type:** Learn
**Prerequisites:** A Philosophy of Streaming Systems
**Time:** ~30 min

---

## Source

This lesson is an original explanation of the ideas covered in **Chapter 14** of *[Designing Data-Intensive Applications](https://dataintensive.net/) (2nd ed.)* by Martin Kleppmann (O'Reilly, 2020). No text from the book is reproduced here — the prose, examples, and diagrams below are an independent teaching adaptation written for this course. For the definitive, in-depth treatment, read the chapter itself.

---

## The Problem

You are about to ship a model that decides who gets a loan, who gets flagged for fraud review, whose resume reaches a human recruiter, or whose insurance premium goes up. The training pipeline is solid, the offline evaluation metrics look great, and the on-call rotation is staffed. Nothing in your architecture diagram tells you whether the system is fair, whether it is legal, or whether it is quietly encoding last decade's discrimination into next decade's decisions. That gap is not a data-engineering problem you can close with more compute — it is a design problem, and if you don't own it, nobody upstream of you will either.

At the same time, every service you operate is collecting data about people who never explicitly agreed to be profiled at this resolution: click streams, location traces, device fingerprints, social graphs. Each field felt justified in isolation — better recommendations, fraud detection, capacity planning — but the union of all those fields is a surveillance capability you did not set out to build and cannot fully secure. A breach of that dataset, a subpoena for it, or a repurposing of it two years from now by a team that never read your original design doc are all failure modes with your name on the postmortem.

The rest of this lesson closes that gap before it becomes an incident: how predictive systems cause harm even when they are statistically accurate, how to engineer privacy into a system instead of bolting it on afterward, and where you — specifically, as the engineer holding the keyboard — are the last checkpoint before a design ships.

---

## The Concept

### Predictive analytics: what the score doesn't tell you

**Predictive analytics** is the practice of turning historical records into a score that stands in for a decision about a specific person: approve or deny the loan, route the resume to a human or auto-reject it, flag the transaction or let it through, price the insurance policy higher or lower. The pitch is always the same — a model, trained on enough past outcomes, can predict future outcomes more accurately and more cheaply than a human reviewer. That pitch is often true on the metric the team optimized for, and it is often incomplete in a way that only shows up once the system is in production and touching real lives.

The core trap is treating "accurate" and "fair" as the same property. They are not, and they cannot always be made to coincide. A model can hit 90% overall accuracy and still be systematically wrong about a specific subgroup in a way that matters enormously to the people in that subgroup, while barely moving the aggregate number the dashboard shows you.

### Bias and discrimination

Bias gets into a model through three well-worn paths, and it is worth naming them because "the model is biased" is too vague to act on:

- **Label bias.** The historical outcome you trained on was itself a biased human decision — for example, using "was this applicant approved by a loan officer" as ground truth bakes in whatever bias the loan officers had.
- **Sampling bias.** The training data over-represents some populations and under-represents others, so the model has seen too few examples to learn an accurate pattern for the under-represented group.
- **Proxy bias.** A feature that looks neutral — zip code, school attended, name, even font choice on a resume — correlates strongly with a protected characteristic like race, gender, or national origin, so the model learns the protected characteristic indirectly even if you never fed it in directly.

**Worked example: why equal calibration does not mean equal treatment.**
Suppose a lending model scores applicants and flags anyone with a predicted default probability above a threshold as "high risk." The model is well-calibrated: among everyone it labels high-risk, 40% actually default, regardless of which group they belong to. That sounds fair — the score means the same thing for everyone. Now walk the numbers for two groups of 5,000 applicants each, where Group A has a higher underlying default rate (12%) than Group B (3%), driven by income volatility that correlates with a protected characteristic:

- Group A: 5,000 applicants, 600 true defaulters (12%), 4,400 non-defaulters. The model flags 1,000 people as high-risk; calibration holds, so 400 of the 1,000 flagged actually default, leaving 600 flagged people who will not default.
- Group B: 5,000 applicants, 150 true defaulters (3%), 4,850 non-defaulters. The model flags 250 people as high-risk; 100 of those actually default, leaving 150 flagged people who will not default.

Now compute the false-positive rate — the fraction of people who *never default* but still get labeled high-risk:

- Group A: 600 wrongly flagged ÷ 4,400 non-defaulters = **13.6%**
- Group B: 150 wrongly flagged ÷ 4,850 non-defaulters = **3.1%**

Both groups get an equally trustworthy score (40% of "high risk" really defaults, in both groups), yet a non-defaulting member of Group A is more than four times as likely to be wrongly denied credit as a non-defaulting member of Group B. This is not a modeling bug you can patch with more training data — it is a mathematical consequence of unequal base rates, and it is why "the model is calibrated" is not a defense against a **discrimination** complaint. You have to decide, explicitly and before shipping, which fairness property you are willing to sacrifice, because you generally cannot have all of them at once.

| Fairness notion | What it guarantees | What it sacrifices when base rates differ |
|---|---|---|
| Calibration / predictive parity | A given score means the same thing in every group | Equal false-positive and false-negative rates across groups |
| Equalized false-positive rate | Non-defaulters are equally likely to be wrongly flagged in every group | Calibration — a score of 0.4 may mean different real risk in different groups |
| Equalized false-negative rate | Defaulters are equally likely to be caught in every group | Calibration and equalized false-positive rate simultaneously |
| Demographic parity | Equal flagging rate across groups regardless of outcome | Accuracy — you flag people with genuinely different risk profiles at the same rate |

### Feedback loops that amplify bias

A single unfair decision is bad. A **feedback loops** problem is worse, because it turns a one-time bias into a self-reinforcing cycle: the model's output becomes tomorrow's training input, and each round trip through the loop makes the disparity larger, not smaller.

```mermaid
flowchart TD
    A["Historical arrest data over-represents one neighborhood"] --> B["Train patrol allocation model"]
    B --> C["Model flags neighborhood as high risk"]
    C --> D["More patrol officers sent there"]
    D --> E["More stops and arrests recorded there, simply because more officers are present"]
    E --> A
    E --> F["Equivalent activity elsewhere goes unrecorded and never enters training data"]
```

Notice that the loop never has to make a factually wrong prediction to cause harm — every arrest it generates is real. The problem is that presence generates evidence, and evidence retrains the model to increase presence, so the model's confidence in its own past decisions keeps compounding regardless of the true underlying rate elsewhere. The same shape shows up in credit models (denying credit suppresses the credit history that would have justified approval next time), content ranking (suppressing a creator's reach suppresses the engagement signal used to decide future reach), and fraud models (blocking a merchant's transactions removes the very data that would show the merchant was legitimate). Whenever a system you're building both makes a decision and later uses the consequences of that decision as a training signal, assume you have built a feedback loop and go looking for which direction it amplifies.

### Automated decisions and accountability

Even a well-calibrated, loop-free model creates an accountability problem the moment a human stops being the one who says yes or no. "The algorithm decided" is not an acceptable answer to the person who was denied a mortgage, and in most regulatory regimes it is not a legally acceptable answer either. Three questions should have a concrete, named answer before an automated decision ships:

1. Who is the accountable owner if this decision is later shown to be systematically wrong for a subgroup?
2. Can the specific decision made about a specific person, on a specific date, be reconstructed from logs — which model version, which input features, which threshold?
3. Is there a path for the affected person to contest the decision and get a human to look at it?

If any of the three has no answer, you have shipped a decision-making system with no accountability structure attached to it, and that gap does not stay theoretical — it becomes the entire content of the incident review the first time a journalist, a regulator, or a lawsuit asks the same three questions.

### Data as surveillance

### Behavioral tracking

Most systems that end up functioning as surveillance did not set out to be one. They accumulated: an event log here for debugging, a session-replay tool there for UX research, a device fingerprint for fraud prevention, a location ping for a "near you" feature. Each addition was individually defensible. The union of all of them, joined on a stable user ID, is a system that can reconstruct where someone was, what they looked at, how long they hesitated, and who they talked to — a capability nobody on the team explicitly designed, reviewed, or signed off on as a whole. **Data as power** is the recognition that this joined dataset is not neutral information sitting in a warehouse; it is leverage over the people it describes, and whoever holds it can use it to predict, influence, or penalize them in ways they never agreed to and cannot see happening.

```mermaid
flowchart LR
    U["User action"] --> C{"Consent check"}
    C -->|"Granted"| L["Event logged with purpose tag"]
    C -->|"Denied"| X["Event dropped, not logged"]
    L --> S["Purpose-scoped store"]
    S --> M["Model or report reads store"]
    M --> D["Automated decision"]
    D --> Au["Audit log entry"]
    Au --> R["Reviewer can reconstruct the decision later"]
```

The diagram above is the shape a responsible pipeline takes: every event carries a purpose tag, every read is scoped to a declared purpose, and every decision leaves an audit trail. Most production pipelines are missing the consent gate, the purpose tag, or the audit step — usually all three — because none of them were needed to make the feature work. They are needed to make the feature accountable, which is a different requirement that nobody assigns a ticket for until something goes wrong.

### Consent asymmetry

**Consent and privacy** frameworks assume something that is rarely true in practice: that the user is in a position to meaningfully negotiate. A cookie banner with "accept all" in bold and "manage preferences" in six-point gray text is not consent, it is consent theater — it exists to generate a checkbox for compliance purposes, not to give the user real control. The asymmetry gets worse, not better, in high-stakes contexts: you cannot decline your employer's monitoring software and keep your job, you cannot decline a bank's data-sharing terms and keep your account, and you cannot decline a hospital's data practices while still receiving care. Treating "the user clicked accept" as proof of informed, voluntary agreement is a legal fiction convenient for the platform and almost never true for the person clicking. When you design a consent flow, the honest question is not "did they click yes" but "did they have a real, low-friction way to say no and keep using the thing they came for."

### Data as a toxic asset and liability

It is tempting to think of a large, rich dataset purely as an asset — more data, more model accuracy, more product value. Security researcher Bruce Schneier popularized a more useful framing: hoarded personal data behaves like a toxic asset, something that generates ongoing liability for as long as you hold it, whether or not you ever use it again.

**Worked example: pricing the liability of "just in case" retention.**
Say your team keeps three years of raw clickstream logs "in case a future team needs them," totaling 50 TB, at a blended storage cost of $0.02 per GB-month.

- Storage cost: 50,000 GB × $0.02/GB-month × 12 months = **$12,000 per year**.
- Now price the liability side. Suppose your security team estimates a 2% annual probability that a dataset of this age, size, and sensitivity is involved in a breach or improper-access incident, and that the fully loaded cost of such an incident — regulatory fines, forensics, notification, remediation, reputational damage — is conservatively $5,000,000.
- Expected annual liability = 0.02 × $5,000,000 = **$100,000 per year**.

The expected liability is more than eight times the storage bill, and that comparison doesn't even count the fact that most of this "just in case" data is never queried for any real purpose. The asset side of the ledger is close to zero for unused data; the liability side is not. This is the arithmetic that should drive retention policy, not "storage is cheap so why not keep it."

### Privacy engineering

Ethics without engineering practice is just a slide in a deck. The techniques below are how the principles above become code, schemas, and pipeline stages.

### Data minimization

Collect only the fields required for the specific, already-declared purpose — not every field that might be useful to some future, unspecified analysis. The discipline is to design the schema backward from the feature, not forward from "what data could we get."

```sql
-- Minimal: only what the fraud-check feature actually needs
CREATE TABLE checkout_fraud_signal (
    session_id     UUID PRIMARY KEY,
    ip_country     TEXT,
    card_bin       TEXT,
    amount_cents   INTEGER,
    created_at     TIMESTAMP
);

-- Not this: collecting everything "in case it's useful later"
-- full_name, home_address, browser_fingerprint, contacts_synced,
-- precise_geolocation, device_accelerometer_trace, ...
```

Every extra column in the second version is a column you now have to secure, retain-limit, delete on request, and explain to a regulator — for a feature that never asked for it.

### Purpose limitation

Minimization controls what you collect; purpose limitation controls what you do with it afterward. Data gathered for fraud detection does not automatically become fair game for marketing segmentation, and data gathered to comply with a legal identity check does not automatically become fair game for a recommendation model. Each new use is a new decision, and it needs its own justification, not a rider on the original consent.

```text
# A purpose-scoped access check, conceptually
def can_read(dataset, requesting_team, declared_purpose):
    if declared_purpose not in dataset.approved_purposes:
        raise PurposeViolation(
            f"{requesting_team} requested {declared_purpose}, "
            f"but {dataset.name} is only approved for {dataset.approved_purposes}"
        )
    return dataset.rows
```

This is not bureaucracy for its own sake — it is the mechanism that prevents "we already have the data" from becoming the justification for a use nobody consented to.

### Retention and deletion

In a single-database application, "delete the user's data" is one `DELETE` statement. In a real distributed system, a deletion request is a fan-out problem, and it's worth sizing that fan-out concretely before you promise a deletion SLA to a regulator.

**Worked example: how many places actually hold a copy of one user's record.**
A mid-sized product has grown the following footprint for user event data over a few years:

| Location | Count |
|---|---|
| Primary OLTP database | 1 |
| Read replicas | 3 |
| CDC stream consumers (search index, feature store, warehouse, fraud cache) | 4 |
| Nightly backup snapshots (35-day retention) | 35 |
| Log aggregation clusters (90-day retention) | 2 |
| **Total distinct locations holding a copy** | **45** |

A "delete my account" request that only touches the primary database has satisfied roughly 1 out of 45 copies. The other 44 need either an active propagation path — the change-data-capture stream in the sequence below is what does this for the live consumers — or a time-bounded retention window that guarantees the copy expires on its own (which is exactly why the backup and log rows above have finite retention numbers instead of "forever").

```mermaid
sequenceDiagram
    participant User
    participant API as Privacy API
    participant Primary as Primary database
    participant Stream as Change stream
    participant Warehouse as Analytics warehouse
    participant Backup as Backup vault
    User->>API: "Request account deletion"
    API->>Primary: "Delete user record"
    Primary->>Stream: "Emit deletion event"
    Stream->>Warehouse: "Propagate delete to downstream tables"
    Stream->>Backup: "Mark record for purge on next rotation"
    API-->>User: "Confirm deletion request accepted"
```

Note the last step: the API can honestly confirm the deletion was *accepted and is propagating*, but it cannot honestly claim the data is already gone everywhere — the backup vault, in this design, purges on its next rotation, not instantly. Promising instant, universal deletion when your own architecture guarantees only eventual deletion is the kind of gap that turns a privacy feature into a false claim.

### Aggregation and differential-privacy-style ideas

Sometimes you don't need per-user data at all — you need a statistic about a population, and the engineering goal becomes making sure that statistic can't be reverse-engineered back into information about one person. Simple aggregation (reporting only counts above some minimum group size) is a first line of defense; adding calibrated random noise to the aggregate — the idea behind differential privacy — is a stronger one, because it protects even against an attacker who already knows almost everything about the dataset except one person's record.

**Worked example: how much noise hides one person.**
A hospital wants to publish the count of patients diagnosed with a rare condition, out of 5,000 total patients — the true count is 37. Using the Laplace mechanism for differential privacy, you add noise drawn from a Laplace distribution with scale `b = sensitivity / epsilon`, where sensitivity is 1 (one person joining or leaving the dataset changes the count by at most 1).

- At **epsilon = 0.5** (a fairly loose privacy budget): `b = 1 / 0.5 = 2`. The Laplace distribution's standard deviation is `b × √2 ≈ 2.8`, so the published count will typically land within about ±3 of 37 — somewhere around 34 to 40. Useful for public health reporting, and no single patient's presence or absence reliably shifts the published number.
- At **epsilon = 0.05** (a much stricter privacy budget): `b = 1 / 0.05 = 20`, standard deviation ≈ 28. The published count could plausibly come back anywhere from roughly 0 to 65 — mathematically much safer for the one patient in question, but close to useless as a statistic.

That trade-off — smaller epsilon means stronger privacy and noisier output — is not a bug in the technique, it is the technique. Picking epsilon is a product decision about how much individual protection you're willing to trade for how much statistical usefulness, and it should be made explicitly, not left at whatever default a library ships with.

| Technique | Protects against | What it costs you | Where it breaks down |
|---|---|---|---|
| Data minimization | Exposure of fields you never needed | Some future flexibility | If "might need it later" quietly becomes policy |
| Pseudonymization (replace name with an ID) | Casual re-identification | Nothing, if the mapping table is truly separated | The mapping table itself becomes the single point of failure |
| Aggregation with a minimum group size | Singling out an individual in a report | Loses per-user detail | Small subgroups still leak through repeated queries |
| Differential privacy (noise addition) | Re-identification even by an attacker with outside knowledge | Statistical noise reduces precision | Epsilon set too loose gives false comfort; too strict gives useless data |

### GDPR-style regulation

Everything above is good engineering practice on its own merits, but regulation is what turns it from "nice to have" into "the business cannot operate without it." Regimes modeled on the EU's General Data Protection Regulation typically grant people a consistent bundle of rights — to know what's held about them, to get a copy of it, to have inaccuracies corrected, to have it deleted, and to object to certain automated decisions being made about them at all — and they place the burden of proof on the organization holding the data, not on the individual asking questions about it. The engineering consequence is that "privacy by design" stops being a slogan: minimization, purpose limitation, retention limits, and decision auditability aren't optional hardening, they are the literal feature set a compliant system has to expose, because a regulator or a user can ask for the receipts at any time.

| Regime (representative) | Core right it grants | What engineering has to supply |
|---|---|---|
| GDPR-style (EU and similar frameworks) | Access, correction, deletion, objection to automated decisions | Export API, correction path, deletion propagation, human-review path |
| CCPA-style (California and similar frameworks) | Know what's collected, opt out of sale/sharing | Data inventory, opt-out flag honored at every downstream consumer |
| Sector-specific (health, finance, children's data) | Heightened consent and minimum-necessary-use rules | Stricter purpose tags, shorter retention, extra audit logging |

Treat this table as a floor, not a ceiling. If your system operates across jurisdictions, the safest default is to engineer to the strictest applicable regime rather than maintain a matrix of regional exceptions — the matrix approach is where deletion and consent bugs live.

### The engineer's responsibility

### What to push back on

None of the above happens if someone in the room doesn't say "wait" before the design is finalized. In practice, the moments worth pushing back on are recognizable and recurring:

- A feature wants a field that isn't needed for its stated purpose "just in case it's useful later."
- Data collected for one purpose is being read by a team building something unrelated.
- A retention period is "indefinite" or "we'll decide later" instead of a number.
- There's no way for a user to see, export, or delete what's held about them.
- A model makes or heavily influences a consequential decision and there's no logged, reconstructable record of why.
- Disparate impact across protected groups was never measured, because nobody asked for the breakdown before launch.

```mermaid
flowchart TD
    A["New feature touches personal data"] --> B{"Is the purpose specific and documented"}
    B -->|"No"| Z["Push back: define the purpose first"]
    B -->|"Yes"| C{"Is collection minimal for that purpose"}
    C -->|"No"| Y["Push back: trim the fields"]
    C -->|"Yes"| D{"Is there a retention limit and deletion path"}
    D -->|"No"| X["Push back: add a TTL and deletion job"]
    D -->|"Yes"| E{"Can a person see, export, and delete their own data"}
    E -->|"No"| W["Push back: add self-service controls"]
    E -->|"Yes"| F{"Can a decision be reconstructed and audited later"}
    F -->|"No"| V["Push back: add decision logging"]
    F -->|"Yes"| G["Ship it"]
```

This checklist is deliberately ordered as a gate, not a suggestion list — each "no" is a design gap, not a launch blocker to be waived by a deadline. Treat a "no" the same way you'd treat a failing test: something to fix, not something to note in a follow-up ticket that never gets prioritized.

### Designing for user agency

The counterpart to pushing back internally is giving the people your system affects real, usable control, not a settings page buried three menus deep that resets on every app update. Concretely: a dashboard that shows what's actually collected in plain language, a genuine one-click export, a deletion path that isn't disguised as a retention-canceling dark pattern, and defaults that favor the user's privacy rather than the platform's data collection. If exercising a privacy right takes more effort than the average user is willing to spend, you have built the appearance of agency rather than the reality of it, and that gap is exactly what regulators and researchers go looking for.

### Auditability of automated decisions

**Auditing and transparency** are what let anyone outside the team that built the system — a user, a regulator, an internal reviewer, or your own future on-call engineer — check whether it's actually doing what it claims. In practice this means: log the model version, the input features, and the output for every consequential decision; keep a model card describing what the model was trained on, its known limitations, and the populations it was validated against; and make sure a specific decision about a specific person on a specific day can be reconstructed later, not just described in the aggregate. A system you cannot audit is a system you are only guessing is fair, and "we believe it's fine" is not a sentence that survives contact with an incident review, a lawsuit, or a journalist with the logs.

---

## Key Terms

| Term | What people say | What it actually means |
|------|----------------|----------------------|
| **Predictive Analytics** | Score them | Using historical data to assign a risk score to a person (credit, churn, recidivism). Often inaccurate, often biased. |
| **Discrimination, Feedback Loops** | Bias compounds | When a model's output becomes an input to the next training cycle, small biases amplify into large unfairness. |
| **Consent and Privacy** | GDPR, CCPA | The legal and ethical frameworks that govern what data you may collect, retain, and use. |
| **Data as Power** | Who holds it | The recognition that data is not just information — it is leverage, and concentrated data is concentrated power. |
| **Auditing and Transparency** | Show your work | The practices — logs, model cards, third-party audits — that let outsiders evaluate whether a system is doing the right thing. |

---

## Exercises

**Easy:** Read one model's data sheet. List three data sources, two potential biases, and one mitigation.

**Medium:** Pick a feature in a product you use. Describe the data flow that makes it work, the consent path, and one risk you would flag in design review.

**Hard:** Draft a one-page ethics checklist for shipping a recommendation model in a hiring product. What would you refuse to ship?

---

## Further Reading

- [Designing Data-Intensive Applications (2nd ed.) — Martin Kleppmann, O'Reilly 2020](https://dataintensive.net/) — the source of this chapter. Read the entire book; it is the single best foundation for any data-systems work.
- The companion lessons in this phase cover the same ground from a systems-design perspective; work through them in order (Ch 1 → Ch 14) for the most coherent build-up.
- Phase 4 lessons (Databases & Storage) and Phase 6 (Scalability) put this theory into production-tooling context.
