# Vibecoder mode — when the reader doesn't write code

The most common user of this skill is not a staff engineer. It is someone who shipped a working app with an AI agent, has real users, and cannot read the whole codebase. They are not asking for a lecture on Parnas. They are asking **"is this safe to ship, and what do I fix next?"**

The skill does not get easier in this mode. The finding, the evidence and the verification stay exactly as strict. Only the *presentation* changes.

## The output contract

1. **Verdict first.** One line before anything else: `SAFE TO SHIP` / `FIX ONE THING FIRST` / `STOP — this can lose data`. If you cannot tell, say `CAN'T TELL YET` and name the one check that would settle it.
2. **Plain language first, law in brackets second.** "Anyone can read other people's invoices by changing the number in the URL (Saltzer–Schroeder, complete mediation)." Not the reverse.
3. **Translate severity into consequences**, not adjectives: *who* gets hurt, *when*, and *how badly*. "A double charge is not a bug report, it is a refund and a chargeback fee."
4. **Five findings maximum.** Ordered by consequence. Five real findings beat twenty generic ones — that rule already applies, and here it is also a UI constraint: a wall of text means the user fixes nothing.
5. **One next action per finding**, addressed to a human: what to change, in which file, and whether the user does it or hands it back to the agent.
6. **Effort tag:** `5 min` / `1 hour` / `needs a decision`. A non-engineer triages by cost, then by severity.
7. **No unexplained jargon.** If a term has to appear, gloss it in one clause the first time.
8. **Say what you could not check.** "I could not verify the payment provider's response without credentials" is worth more than a confident guess.
9. **Never declare done without a check.** Give the exact command to run and the output that means it worked.

## The 30-minute triage

When the request is "just look at it", walk these in order and mark each `pass` / `fail` / `can't tell`. Stop at the first `fail` that can hurt a user or the owner's money.

| # | Check | Fail looks like |
|---|---|---|
| 1 | **Secrets** | Keys in the client bundle, `.env` committed, tokens in logs |
| 2 | **Authorization** | Endpoint trusts an id from the request; admin checks only in the UI |
| 3 | **Money path** | Charge/credit without idempotency; retries that can charge twice |
| 4 | **Data loss** | Delete without confirmation or soft delete; no backup; migrations that drop columns |
| 5 | **Input** | Trusting client-side validation; raw SQL string building |
| 6 | **Errors** | `catch {}` that swallows; failures invisible to the user and to the logs |
| 7 | **Dependencies** | Unknown packages with no pinning; abandoned libs holding up the app |
| 8 | **Performance cliff** | Unbounded list queries, N+1 loops, images straight from the camera |
| 9 | **Rollback** | Deploy has no way back; the previous version is not runnable |

## What AI-generated code fails at

These are the recurring shapes, in rough order of how much damage they do. Name the shape, not the vibe.

- **Missing ownership check.** The endpoint accepts `userId`/`orderId` from the request and returns the row. The single most common real vulnerability in generated CRUD apps.
- **Client-side-only rules.** Plan limits, role checks, price calculation: enforced in the browser and re-derived from the request on the server.
- **Swallowed failure.** `except: pass`, `catch {}`, `.catch(() => {})` — the UI shows success while the write failed.
- **Retries without idempotency.** Timeout on a payment or email becomes a duplicate side effect.
- **Duplicated feature, one copy fixed.** The same handler in three files; the next change lands in one.
- **Unbounded work.** `SELECT *` with no `LIMIT`, fetching all rows then filtering in code, N+1 in a loop, synchronous calls in a render path.
- **Type escapes.** `any`, `as unknown as`, `# type: ignore`, `!` — each one is a hole where the compiler used to check.
- **Tautological tests.** Tests that assert mocks, snapshots regenerated until green, or no tests at all behind "100% coverage".
- **Dead scaffolding.** Unused imports, abandoned alternate implementations, feature flags for features that shipped, TODOs carrying business rules.
- **Prompt-only business rules.** The behaviour exists because the prompt said so, in no file, testable by nobody.
- **Over-abstraction for one caller.** Config objects, plugin systems and six layers of indirection around a single screen.

## Handing work back

- One change per commit, refactor separate from behaviour change. A 400-line "cleanup" cannot be reviewed, cannot be reverted, and buries the bug you were looking for.
- Prefer the 5-line fix over the rewrite unless the structure is what breaks. Say which you chose and why.
- When a finding needs a decision (schema, vendor, price logic), stop and present the trade-off with a recommendation instead of deciding silently.
- Close with: what changed, what proves it, what is still unverified.

## Do not

- Do not inflate severity for style. Naming stays `NIT`, and `NIT` means "ignore me if you're busy".
- Do not rewrite working code to match your taste. The codebase's conventions win (see *Rules* in `SKILL.md`).
- Do not produce a 30-item audit for a 200-line app. Pick the five that change the outcome.
- Do not claim runtime behaviour you did not observe, and do not pretend a check passed because it looks right.
