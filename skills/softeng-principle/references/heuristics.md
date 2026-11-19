# Heuristics for AUDIT

## Audit lenses

Pick the lenses the scope needs. For a code change, the default set is the first four. Each lens has a question, the typical failures, and where to read more.

1. **Correctness & failure.** Does it do what it claims, including when things go wrong?
   Typical failures: unhandled error path, timeout treated as failure (work may have happened), retry without idempotency, race between read and write, off-by-one on pagination, timezone/locale bugs, floats for money, missing transaction boundary, state transition that skips a guard.
   Read: `patterns.md`, `states-failures.md`.
2. **Security.** Can an untrusted party read, change or break what they shouldn't?
   Typical failures: missing object-level authorization (IDOR), input reaching SQL/shell/HTML/templates unencoded, secrets in code/logs/binaries, overly broad tokens or IAM roles, verbose errors leaking internals, unverified webhooks, vulnerable or unpinned dependencies.
   Read: `security.md`.
3. **Complexity & simplicity.** Is there more machinery than the problem needs?
   Typical failures: shallow pass-through layers, speculative generality, a shared helper with caller-specific flags, two ways to do one thing, config nobody changes, conditionals bolted onto an unrelated flow, refactors that move complexity instead of removing it.
   Read: `code-health.md`, `laws.md` (Tesler, Parnas, YAGNI, Gall).
4. **Readability.** Can the next engineer (or agent) understand and change it safely without the author?
   Typical failures: names that lie or say nothing (`data`, `handle`, `process2`), one concept with several names, deep nesting, functions doing several things at different levels of abstraction, comments that repeat the code while the *why* is missing, magic numbers, tests that don't say what behaviour they protect.
   Read: `code-health.md`.
5. **Contracts & compatibility.** Will consumers break?
   Typical failures: renamed/removed field, changed default, changed error shape or status, tightened validation, new required parameter, enum value added without a client fallback, migration that breaks the running version, mobile clients from older releases.
   Read: `contracts.md`, `mobile.md`.
6. **Operability.** At 3 a.m., can the on-call engineer tell what is wrong and act?
   Typical failures: no SLI for the critical path, unstructured logs, missing correlation/trace ID, alerts on causes instead of symptoms, alert without runbook, no way to disable the feature, PII in logs.
   Read: `operability.md`.
7. **Performance & capacity.** Does it hold under real load and data size?
   Typical failures: N+1 queries, unbounded queries and result sets, missing index for the new filter, synchronous remote call on a hot path, unbounded queue or cache, work on the UI thread, pool sizes that ignore Little's Law.
   Read: `patterns.md`, `laws.md` (Amdahl, Little, Tail at Scale, Knuth).
8. **Delivery.** Can it be shipped, observed and reversed safely?
   Typical failures: one giant diff, refactor mixed with behaviour change, no flag for a risky path, migration not split into expand/contract, rollback path untested, CI check silenced to get green.
   Read: `delivery-flow.md`.
9. **Mobile.** Does it survive the device, the OS and the store?
   Read: `mobile.md`.

## Ousterhout's red flags (complexity)

From *A Philosophy of Software Design*. Each one is a signal to look closer, not an automatic finding.

| Red flag | What it looks like |
|---|---|
| Shallow module | Interface about as complex as the implementation |
| Information leakage | One design decision reflected in several modules |
| Temporal decomposition | Structure follows the order things happen, not the knowledge they hide |
| Overexposure | Callers must learn rarely used features to use common ones |
| Pass-through method | A method that only forwards its arguments to another with a similar signature |
| Repetition | The same non-trivial code appears in several places |
| Special-general mixture | General-purpose code mixed with code for one special case |
| Conjoined methods | You can't understand one method without reading another |
| Comment repeats code | The comment says what the code already says |
| Implementation in interface docs | Interface comments describe internals callers don't need |
| Vague name | Name too generic to convey meaning |
| Hard to pick name | Usually a sign the thing has no clear single purpose |
| Hard to describe | If the doc comment must be long to be complete, the design is suspect |
| Nonobvious code | Behaviour or meaning can't be understood quickly |

## Nygard's stability antipatterns (production behaviour)

Integration points without timeouts · chain reactions (one node fails, load shifts, the next fails) · cascading failures across tiers · users (and bots) in numbers you didn't plan for · blocked threads · self-denial attacks (your own marketing email takes you down) · scaling effects (point-to-point that worked at 3 nodes fails at 30) · unbalanced capacities · dogpile (everyone retries/refreshes at once) · force multiplier (automation amplifying a mistake) · slow responses (worse than failures) · unbounded result sets.

## Cook's lens for incidents and postmortems

- Was the system already running degraded before the trigger? Which latent conditions lined up?
- Does the write-up list several contributing factors, or stop at one "root cause"?
- Does it judge people with hindsight, or describe what they knew and saw at the time?
- Which of the fixes add defence in more than one layer?

## Severity scale

| Level | Meaning | Rule of thumb |
|---|---|---|
| **BLOCKER** | Data loss or corruption, exploitable security flaw, outage or cascading failure, irreversible damage, breaks clients in the field | Fix before merge/release |
| **MAJOR** | Likely failure under realistic conditions; complexity that makes the next change risky; critical path not observable | Fix in this change or the next |
| **MINOR** | Real but contained; easy workaround; low frequency | Schedule |
| **NIT** | Style, naming taste, polish | Author may ignore |

Severity combines **likelihood** (how often the triggering condition happens), **blast radius** (one request … everyone), **reversibility** (can it be undone, and how fast) and **detectability** (silent corruption is worse than a loud error). A security finding's likelihood is about whether an attacker *can* trigger it, not whether anyone has yet.

Add `· pre-existing` to findings that exist in the base, so they don't block an unrelated change: `[MAJOR · pre-existing]`.

## Audit walk-through checklist

- Can you state in one sentence what this change/module/service is for? Is there one obvious entry point?
- Walk the primary path end to end, then each unhappy path: invalid input, dependency slow, dependency down, timeout after success, duplicate request, concurrent edit, partial batch failure, expired credentials, old client, rollback mid-way.
- **Trace across the boundary**: read the caller and the callee, the producer and the consumer, the migration and the code that runs during it.
- **Trust boundaries**: where does untrusted data enter? Is it validated there and authorised per object?
- **Every remote call**: timeout? retry policy? idempotent? what happens on failure?
- **Every write**: transaction boundary? invariant protected? duplicate-safe?
- **Every new observable** (field, status, error text, ordering): is it intended as a contract?
- **Names**: one term per concept across code, API, DB and UI copy. Three names for one thing is a finding.
- **Dead and duplicate paths**: two implementations of the same rule; flags that are always on; code no traffic reaches.
- **Leaked internals**: stack traces, SQL, internal hostnames, raw exceptions or enum values returned to clients or shown to users.
- **Silenced checks**: new `@ts-ignore`, `eslint-disable`, `noqa`, `@SuppressWarnings`, skipped/xfail tests, loosened assertions, broad `catch` that swallows.
- **Tests**: do they test behaviour or implementation? Would they fail if the code were wrong? Is the bug fix guarded by a test that fails on the old code?
- **Operability**: if this breaks in production, which log, metric or alert tells you, and who gets paged?
- **Reversibility**: how is this turned off or rolled back, and has that path been exercised?
