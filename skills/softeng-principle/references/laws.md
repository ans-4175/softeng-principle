# Laws and principles

Each entry gives the principle, how to apply it, the misuse to avoid, and its neighbours. Thresholds are targets from research, platform policy or common practice; they are not hard limits.

## Complexity and design

### Essential vs. accidental complexity (Brooks) / Tesler's Law — conservation of complexity
Brooks (*No Silver Bullet*, 1986): *essential* complexity comes from the problem; *accidental* complexity comes from our tools and choices. Tesler: the essential part can't be removed, only moved. The question is who carries it: the module or its callers, the platform or every team, the system or the operator.
- Remove accidental complexity first: needless layers, config nobody changes, two ways to do one thing.
- Put essential complexity where it is handled once: inside a deep module, a shared library, the platform. "Pull complexity downwards" (Ousterhout): the implementer suffers so callers don't.
- **Misuse:** a "simplification" that just moves the complexity to callers, operators or support. Measure by outcomes: defects, change time, incidents, questions asked; not by line count.
- Neighbours: Parnas (where to hide it), YAGNI (don't create it), Gall (grow it slowly).

### Information hiding (Parnas, 1972) / deep modules (Ousterhout)
Decompose by *decisions likely to change*, not by processing steps. Each module hides one design decision behind an interface that doesn't reveal it. A **deep** module has a small interface and a large implementation; a **shallow** one has an interface nearly as complex as what it hides.
- Ask of each boundary: which decision does it hide? If none, it's a pass-through.
- Information leakage, where one decision is reflected in several modules (e.g. a file format known by reader and writer), is the main coupling smell.
- **Misuse:** "small classes/functions everywhere" producing many shallow modules and pass-through methods. Count the concepts a caller must learn, not the size of each unit.
- Neighbours: Law of Demeter, connascence, Conway (team boundaries should match module boundaries).

### Law of Leaky Abstractions (Spolsky)
All non-trivial abstractions leak: ORMs leak SQL and N+1s, RPC leaks the network, cross-platform UI leaks the platform, the cloud leaks the region.
- Know at least one layer below the one you work in. Design abstractions so the leak is visible (explicit async, explicit errors, explicit batching), not hidden.
- **Misuse:** using an abstraction as a reason not to understand the layer below; or refusing all abstraction because it leaks.
- Neighbours: Fallacies of Distributed Computing (the network leaks through every RPC).

### KISS / YAGNI
Build the simplest thing that meets today's real requirement. Don't build for hypothetical future needs; their cost is paid now, their value maybe never.
- Speculative generality: parameters nobody passes, plugin systems with one plugin, interfaces with one implementation "for testing".
- **Misuse:** citing YAGNI to skip error handling, security, observability, migrations or compatibility. Those are requirements of running software, not speculation. Also: choices that are expensive to reverse later (public API shape, data model) deserve thought now.
- Neighbours: Gall, Rule of Three, one-way vs two-way doors.

### DRY, Rule of Three and the wrong abstraction (Hunt & Thomas; Metz)
DRY means every piece of *knowledge* has one authoritative representation. It is about knowledge, not text. "Duplication is far cheaper than the wrong abstraction" (Sandi Metz).
- Two places that encode the same business rule must change together: unify them.
- Two pieces of code that merely look alike but change for different reasons: leave them. Wait for the third occurrence before extracting.
- A shared helper that grows flags and `if (caller == X)` branches is a wrong abstraction: inline it back, then re-extract what is truly common.
- **Misuse:** DRY applied to tests (prefer DAMP: descriptive and meaningful phrases) and to coincidental similarity.

### Kernighan's Law
"Debugging is twice as hard as writing the code in the first place. Therefore, if you write the code as cleverly as possible, you are, by definition, not smart enough to debug it."
- Prefer obvious code over clever code. Cleverness is acceptable only in a hot path with a measured need, isolated and commented with the why.
- Neighbours: Least Astonishment, code-health readability checklist.

### Principle of Least Astonishment
A component should behave the way its users (callers, readers, operators) expect from its name, signature, platform and neighbours. This is Jakob's Law for code: idiomatic code is code that doesn't surprise.
- Names match behaviour (a `get` doesn't write). Side effects are visible. Defaults are the safe, common case. Follow the language's and framework's idioms.
- **Misuse:** "least astonishment" as an excuse never to improve a bad convention. Change it deliberately, everywhere, with a migration, not in one corner.

## Change, evolution and contracts

### Hyrum's Law — implicit interfaces
"With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on by somebody."
- Every observable is a commitment: field order, error text, timing, default sort, null vs missing, HTTP status, rounding.
- Expose less. Make unspecified things visibly unspecified (randomise map order, return opaque cursors, don't leak internal IDs).
- Plan deprecation at design time; see `contracts.md`.
- **Misuse:** "it's not documented, so changing it is safe". Also: freezing everything forever; instead, measure usage and migrate deliberately.
- Neighbours: Postel (+ RFC 9413), One-Version Rule, old clients live forever (`mobile.md`).

### Postel's Law (Robustness Principle) and RFC 9413
"Be conservative in what you send, be liberal in what you accept." RFC 9413 (IAB, 2023) notes that unbounded leniency lets bad senders persist, and their quirks become de-facto protocol (Hyrum).
- At a user-facing input boundary: accept reasonable variants, normalise once, store and emit one canonical form.
- Between systems you control or with a maintained protocol: validate strictly, reject clearly, fix the sender.
- **Misuse:** silently accepting malformed data deep inside a system, where it corrupts state later.

### Lehman's Laws of software evolution
A system that is used must keep changing or it becomes less useful (continuing change), and its complexity grows unless work is done to reduce it (increasing complexity).
- Budget maintenance as a permanent cost, not a project. Track dependency age, deprecated APIs, dead code.
- Neighbours: technical debt, Boy Scout Rule, deprecation.

### Gall's Law
"A complex system that works is invariably found to have evolved from a simple system that worked. A complex system designed from scratch never works and cannot be patched up to make it work."
- Start with a walking skeleton: thin, end-to-end, deployed. Grow it in slices that each work.
- For rewrites: strangler fig plus differential testing against the old system (`verification.md`), not a big-bang cutover.
- **Misuse:** "start simple" as a reason to skip a data model or contract that is hard to change later.
- Neighbours: Second-System Effect (the bloated rewrite), YAGNI.

### Chesterton's Fence
Don't remove something until you know why it was put there.
- Before deleting a check, a retry, a weird branch or a config flag: `git blame`, the linked ticket/ADR, tests that cover it, production traffic that hits it.
- **Misuse:** treating every fence as sacred. Accumulated code often has no surviving reason; if the investigation finds none and telemetry shows no use, remove it.

## Distributed systems and performance

### Fallacies of Distributed Computing (Deutsch, Gosling)
Eight false assumptions: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology doesn't change; there is one administrator; transport cost is zero; the network is homogeneous.
- Every remote call needs a timeout, a retry policy (bounded, with backoff and jitter) only if the operation is idempotent, and a decision for what happens when it fails.
- A timeout means *unknown outcome*, not failure. The work may have happened.
- **Misuse:** "add retries" without idempotency, which turns a timeout into a duplicate charge; or retries at every layer, which multiplies load during an outage (retry storm).
- Neighbours: idempotency, circuit breaker, Tail at Scale (`patterns.md`).

### CAP → PACELC
CAP (Brewer): *during a network partition*, a system chooses consistency or availability. PACELC (Abadi): *if Partition* choose A or C, *Else* choose Latency or Consistency. The else-branch is where systems live most of the time.
- Decide per operation, not per database: balance and inventory may need consistency; a feed can be eventually consistent.
- **Misuse:** "pick 2 of 3". Partition tolerance is not optional for a distributed system.
- Neighbours: idempotency, outbox, read-your-writes (`patterns.md`).

### Little's Law
`L = λ × W`: items in the system = arrival rate × time each spends in it. It holds for any stable queue: thread pools, connection pools, message queues, a team's backlog.
- Size pools from it: 200 req/s × 0.05s = 10 concurrent requests in flight on average; plan headroom above that.
- Lead time falls when work in progress (WIP) falls at the same throughput.
- Neighbours: Kingman, Theory of Constraints.

### Kingman's formula — utilisation and waiting
Waiting time in a queue grows roughly with `ρ / (1 − ρ)` of utilisation, multiplied by variability. At 50% busy the wait is modest; at 90% it is ~9×; near 100% it explodes.
- Keep headroom on servers, databases, and on people who are a shared step (reviewers, release managers, the one DBA).
- **Misuse:** maximising utilisation as an efficiency goal. Full utilisation means long queues.

### Amdahl's Law (and Gustafson's)
The speedup from improving one part is limited by the fraction of time that part takes. If the database is 80% of latency, a perfect cache in front of the 20% saves at most 20%.
- Profile first, then attack the largest fraction. Serial sections cap parallel speedup.
- Gustafson: with more resources people solve bigger problems, so parallelism pays off as problem size grows.

### Tail at Scale (Dean & Barroso)
With fan-out, the slowest component sets the response time. If one call has a 1% chance of being slow, a request fanning out to 100 such calls is slow ~63% of the time.
- Measure and set targets on p95/p99, not averages. Reduce fan-out, set per-call deadlines, consider hedged requests for idempotent reads.
- **Misuse:** dashboards that show only the mean.

### Premature optimization (Knuth) — measure first
Full quote: "We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil. Yet we should not pass up our opportunities in that critical 3%."
- Optimise the measured hot path. Keep a benchmark or profile as the evidence.
- Architecture-level performance is design, not premature: N+1 queries, unbounded queries, chatty APIs, missing pagination, synchronous calls on a hot path.
- **Misuse:** citing the first half to dismiss latency budgets and capacity planning.
- Neighbours: Amdahl, Tail at Scale, Little.

## Reliability and operations

### Embracing risk / error budgets (Google SRE)
100% reliability is the wrong target: users can't tell 99.99% from 100% through their own unreliable networks, and each nine costs more. Pick an SLO from what users need; the error budget (1 − SLO) is spent on change.
- Budget left: ship. Budget burnt: slow down, spend effort on reliability. The budget makes the trade-off neutral instead of a fight.
- **Misuse:** SLO = SLA; SLOs with no consequence when breached; SLOs on internal metrics users don't feel.
- Neighbours: symptom-based alerting, DORA (`operability.md`, `delivery-flow.md`).

### How Complex Systems Fail (Cook) — degraded mode and no single root cause
Eighteen observations; the ones that most change engineering decisions:
- Complex systems always run in degraded mode, with latent failures present (#4, #5).
- Catastrophe needs multiple failures; post-accident attribution to a single root cause is wrong (#3, #7).
- Hindsight bias distorts how human performance is judged (#8). Change introduces new forms of failure (#14). Safety is a property of the system, not of its components (#16).
- Apply: postmortems list contributing factors and fix several layers; design for running while degraded.
- **Misuse:** "5 whys" that ends at a person ("human error").

### Release It! stability patterns (Nygard)
Integration points are the number-one killer of systems. The stability patterns: timeouts, circuit breaker, bulkheads, steady state (purge what grows), fail fast, let it crash, handshaking, backpressure, governor, test harness.
- Pick the antipattern first (cascading failure, blocked threads, unbounded result sets, slow responses, self-denial attacks, dogpile), then the pattern that answers it (`patterns.md`).
- Neighbours: Fallacies, Tail at Scale, Kingman.

### Blast radius and reversibility
Every change and every failure has a radius: one request, one user, one tenant, one region, everyone. Reduce it before you reduce the probability.
- Staged rollout, cells/shards, per-tenant flags, rate limits, bulkheads, separate credentials per service.
- Prefer changes that are fast to reverse; when a change can't be reversed (data deletion, a shipped mobile binary, a public API), treat it as a one-way door.

## Delivery and teams

### Small batches / "Faster is safer"
Smaller changes are easier to review, test, deploy and roll back, and when they fail the cause is obvious. Deploying often keeps batch size small.
- Aim for reviewable diffs (~100 lines is a useful target, not a rule); split by vertical slice, separate refactors from behaviour changes; use flags to merge unfinished work dark.
- DORA research: throughput and stability are correlated, not traded off.
- Neighbours: Little (WIP), DORA, trunk-based development.

### Shift left
Catch problems at the cheapest stage: editor and types, pre-commit, CI, staging, canary, production, in that order of rising cost.
- Fast checks run first and locally. Slow checks run before integration.
- **Misuse:** piling everything into CI until the pipeline takes 40 minutes and engineers batch changes to avoid it.

### Theory of Constraints (Goldratt)
The throughput of a system is set by its bottleneck. Improving anything else doesn't help and can make it worse by piling up inventory.
- Find the step where work waits longest (often review, QA, release approval or environments). Elevate it, subordinate the rest to it.

### Conway's Law / inverse Conway maneuver
"Organizations which design systems are constrained to produce designs which are copies of the communication structures of these organizations."
- Module and service boundaries should match team boundaries. If they don't, one will bend the other. Inverse Conway: shape teams to get the architecture you want.
- **Misuse:** microservices for a team of three; splitting services that one team must always change together.
- Neighbours: team cognitive load (Team Topologies), Parnas.

### Team cognitive load (Team Topologies)
A team can own only as much as it can hold in its head. Too many domains, services or tools per team shows up as slow changes, outages and burnout. This is Miller's Law for teams.
- Give each team a bounded domain; move undifferentiated work into a platform with a good interface (Tesler at the org level).

### Brooks's Law
"Adding manpower to a late software project makes it later." New people need ramp-up from existing people, and communication paths grow as n(n−1)/2.
- **Misuse:** "never add people". The law is about *late* projects and short horizons; on a long project with divisible work, adding people early helps.

### Bus factor
The number of people who would have to disappear before a project stalls. A bus factor of one is a single point of failure.
- Pairing, reviews by a second owner, runbooks, ADRs, rotating on-call.

### Goodhart's Law
"When a measure becomes a target, it ceases to be a good measure."
- 100% coverage produces assertion-free tests; deploy-count targets produce empty deploys; MTTR targets produce early incident closure.
- Use metrics in tension (throughput with stability), and as signals for conversation, not as individual targets.
- Neighbours: DORA's own pitfalls list, Twyman.

## Security

### Saltzer & Schroeder design principles (1975)
Economy of mechanism (keep it small and simple), fail-safe defaults (deny unless allowed), complete mediation (check every access), open design (Kerckhoffs), separation of privilege, least privilege, least common mechanism, psychological acceptability (secure path must be the easy path).
- Apply at every trust boundary; see `security.md`.
- **Misuse:** treating them as a checklist to tick once; they are questions to ask of each new boundary.

### Kerckhoffs's principle
A system must stay secure even if everything about it except the key is public.
- Security by obscurity fails: API keys in a mobile binary or a frontend bundle are public; hidden endpoints get found.
- Neighbours: client can't be trusted (`mobile.md`), secrets handling (`security.md`).

### Defense in depth
No single control is assumed to hold. Layer them so that one failure isn't a breach: validation at the edge *and* parameterised queries *and* least-privileged DB user *and* audit logs.
- This is Cook's #3 applied on purpose: make catastrophe require several failures.

## Deciding

### One-way vs. two-way doors (Bezos)
Two-way door: reversible, decide quickly with a small group, validate in production. One-way door: hard or impossible to reverse, decide slowly and carefully.
- Turn one-way doors into two-way doors where you can: flags, expand/contract migrations, adapters in front of vendors.
- **Misuse:** treating every decision as a one-way door, which slows everything.

### Choose Boring Technology (McKinley) and the Lindy effect
Each team has a few "innovation tokens". Spend them where they differentiate the product; use well-known, proven tools everywhere else. Lindy: technology that has survived long tends to keep surviving.
- New tech costs more than its features: ops knowledge, failure modes, hiring, debugging at 3 a.m.
- **Misuse:** refusing any new tool when the boring one demonstrably fails the requirement.

### Twyman's Law
"Any figure that looks interesting or different is usually wrong." A 40% latency drop or a sudden error-rate cliff is more often an instrumentation change, a sampling change or a broken dashboard than a real effect. Check the measurement first.

### Patterns of mind (use sparingly)
- **Murphy's Law:** design as if every failure that can happen will.
- **Hofstadter's Law / 90-90 rule:** estimates run late, the last 10% takes the other 90%. Use for planning, not for design findings.
- **Law of Triviality (bikeshedding):** reviews spend time inversely to importance. Push nits to linters, spend review on contracts, data and failure modes.
- **Sunk cost:** past spend is not a reason to continue a design.
