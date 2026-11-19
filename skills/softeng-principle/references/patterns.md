# Patterns: decision rules

## Remote calls
Every call across a network gets four decisions: **timeout**, **retry**, **idempotency**, **fallback**.
- **Timeout:** always set one, shorter than the caller's own deadline. Propagate deadlines down the chain so inner calls don't outlive the request.
- **A timeout is an unknown outcome.** The callee may have done the work. Design for it: idempotency keys, or query the status before retrying.
- **Retry** only transient failures (connection reset, 429/503, timeouts on idempotent operations). Never retry 4xx validation errors.
  - Bounded attempts (2–3), exponential backoff with **jitter**, and a retry budget so retries can't exceed a fraction of traffic.
  - Retry at **one** layer. Retries at every layer multiply: 3 layers × 3 attempts = 27 calls per user request during an outage.
- **Circuit breaker** when a dependency is failing: stop calling, fail fast, probe periodically. Pair it with a fallback that is honest (cached/stale marked as such, feature degraded), not a silent fake success.
- **Bulkheads:** separate pools/queues per dependency or tenant so one slow dependency can't take every thread.

## Idempotency
An operation is idempotent if doing it twice has the same effect as doing it once.
- Natural: `PUT` full replacement, `DELETE` of an ID, "set status to X".
- Made idempotent: client-generated **idempotency key** stored with the result under a unique constraint `(key, scope)`; on repeat, return the stored result. Keep keys at least as long as clients may retry.
- Message consumers assume **at-least-once** delivery: dedupe by message ID or make the handler idempotent. "Exactly once" end-to-end is a property you build, not one the broker gives you.
- Money, inventory, notifications and external side effects are the first places to check.

## Writes and consistency
- Protect invariants in the database where possible: unique constraints, foreign keys, check constraints, conditional updates (`UPDATE … WHERE version = ?`). Application-only checks race.
- **Lost update:** read-modify-write without a lock or version. Use optimistic concurrency (version column/ETag) or an atomic update.
- **Dual write** (DB + queue, DB + external API) is not atomic. Use the **transactional outbox**: write the event in the same transaction, publish from the outbox.
- **Sagas** for multi-service workflows: each step has a compensating action; record the saga state.
- **Read-your-writes:** after a write, a user expects to see it. With replicas or caches, route the next read to the primary or carry a version.

## Errors
Order of preference: **prevent → detect → contain → communicate → recover** (the same order as in interaction design).
- **Prevent:** types and constraints make invalid states unrepresentable; parse, don't validate (convert input to a typed value once at the boundary).
- **Detect** at the boundary, early: validate input on arrival, not three services later.
- **Contain:** fail the request, not the process; fail the feature, not the app (bulkheads, error boundaries).
- **Communicate:** one error shape across the API (machine code + human message + correlation ID). Map internal exceptions to stable public codes; never leak stack traces or SQL.
- **Recover:** retries for transient errors, compensations for partial work, dead-letter queues with an owner and a replay tool.
- Don't swallow: a `catch` that logs and continues must be a deliberate, documented decision. Fail closed for security checks.

## Pagination and bounded work
- Every list endpoint and query is bounded: default and maximum page size.
- Cursor (keyset) pagination for large or changing data; offset pagination skips/duplicates rows when data shifts and gets slow at depth.
- Cursors are opaque (Hyrum: clients will parse anything readable).
- Batch jobs process in chunks with checkpoints, so a failure resumes instead of restarting.

## Caching
- Decide per cache: what is the source of truth, the staleness users can tolerate, the invalidation trigger, and the behaviour on a cold cache.
- Prevent stampedes: request coalescing, jittered TTLs, serve-stale-while-revalidate.
- Never cache per-user or authorised data under a shared key. Include tenant/user/permission in the key or don't cache.
- Bounded size with eviction. An unbounded in-memory cache is a memory leak with good intentions (Nygard: steady state).

## Queues and background work
- Every queue has a bound, a consumer owner, a dead-letter queue, and a metric for age of the oldest message (Little: depth alone hides waiting time).
- Backpressure: when the consumer is behind, slow or reject producers rather than growing forever.
- Jobs are idempotent and resumable; scheduled jobs are safe when two instances run at once (lock or lease).

## Feature flags
- Use for: dark launches, staged rollout, kill switches, experiments. Each flag has an owner and a removal date.
- Default to the safe value when the flag service is unreachable.
- Remove flags after full rollout; stale flags multiply the states to test (2ⁿ).
- Kill switches for risky paths, especially in mobile where the binary can't be rolled back.

## Schema and data migrations (expand/contract)
1. **Expand:** add the new column/table/field, nullable or with a default; deploy code that writes both and reads old.
2. **Migrate:** backfill in batches, with progress and a resume point; verify counts and checksums.
3. **Switch:** read new (behind a flag); keep writing both.
4. **Contract:** stop writing old; after a safe period (and after old app versions are gone), drop it.
- Every step is compatible with the code version before and after it, because both run during a deploy.
- Avoid long locks: add indexes concurrently, avoid table rewrites on large tables during traffic.
- Destructive steps (drop, delete) are one-way doors: backup verified, separate change, human approval.

## Concurrency
- Shared mutable state needs one owner or one lock discipline. Document which.
- Prefer immutable data and message passing; keep critical sections small; never call remote services while holding a lock.
- Model hairy concurrency (locks, leases, replication) as a state machine and test it with properties or a model checker (`verification.md`).

## Configuration
- Config is validated at startup, typed, with safe defaults; the process refuses to start on invalid config instead of failing later.
- Separate config (varies per environment) from code (12-Factor). Secrets aren't config files in the repo.
- Every config knob is a branch to test. Remove knobs nobody changes (Hick's Law for operators).
