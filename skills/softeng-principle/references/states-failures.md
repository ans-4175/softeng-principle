# States and failure modes

## Modelling with a state machine
Use one when an entity, job or flow has several interacting conditions: an order, a payment, a booking, a sync job, a deployment, a mobile screen with loading/error/editing.

1. List the **states**. They are mutually exclusive: the thing is in exactly one at a time.
2. List the **events**: user actions, API responses, webhooks, timeouts, scheduled ticks.
3. Write the **transitions** as `state + event → state`.
4. Add **guards**: conditions that must hold (isPaid, hasStock, isOwner).
5. Add **actions**: side effects on transition (charge, emit event, notify, log).
6. Check it:
   - Every state has an exit; no dead ends ("pending" forever).
   - Every async state handles success, failure **and** timeout/unknown.
   - Duplicate and out-of-order events are safe (webhooks arrive twice, late, or before the API response).
   - Impossible combinations can't be represented. Replace scattered booleans (`isPaid`, `isCancelled`, `isRefunded`) with one status field plus a transition function.
   - Every transition is enforced in one place, ideally with a conditional update (`WHERE status = 'pending'`) so concurrent events can't both win.
   - Each state has an owner and, if a human or external system must act, a time limit and an escalation.

Common shapes:
- Payment: `created → pending → (succeeded | failed | expired)`, `succeeded → refund_pending → refunded | partially_refunded`
- Job: `queued → running → (succeeded | failed → retrying → … | dead_lettered)`, plus `cancelled`
- Deploy: `building → canary → (promoting → live | rolling_back → rolled_back)`
- Sync (mobile): `local_only → syncing → synced | conflict | failed(retry)`

Document it as a state × event table or a small diagram. The table doubles as the test matrix: one test (or property) per transition, plus the forbidden ones.

## Failure-mode coverage checklist
For every component that depends on something else, decide what happens in each case. Mark one "n/a" only on purpose:

| Condition | Questions |
|---|---|
| **Dependency slow** | Is there a timeout? Does slowness hold threads/connections? Does the caller's deadline still hold? |
| **Dependency down** | Fail fast (breaker)? Degraded mode? What does the user/caller see? |
| **Timeout after success** | Is the operation idempotent? How is the real outcome discovered? |
| **Duplicate request/event** | Deduped by key? Is a second effect impossible? |
| **Out-of-order events** | Is there a version/sequence check? Does a late "pending" overwrite "paid"? |
| **Partial failure** | Batch of 100, item 57 fails: what about 1–56 and 58–100? Is the result reported per item? |
| **Bad data** | Malformed input, nulls, huge payloads, unexpected enum values: rejected at the boundary? |
| **Overload** | Rate limit, queue bound, load shedding? Which requests are dropped first? |
| **Cold start / empty cache** | Does the first request after deploy stampede the database? |
| **Deploy in progress** | Old and new versions run together: are their reads/writes compatible? |
| **Rollback** | Can the previous version read data the new one wrote? |
| **Clock issues** | Skew between servers or a wrong device clock: does logic depend on wall time? |
| **Credential expiry/rotation** | Does the service recover without a restart? |
| **Disk/memory full, quota hit** | Fails loudly with an alert, or silently stops writing? |
| **Region/zone loss** | What is the recovery objective (RTO/RPO), and has it been tested? |

## FMEA-lite for a design review
For the top 3–5 failure modes: **what fails → effect on users → likelihood → detection (which signal tells us) → mitigation → verification (how we proved the mitigation works)**. The verification column is where most designs are empty; fill it with a test, a game-day or a chaos experiment (`verification.md`).
