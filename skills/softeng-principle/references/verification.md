# Verification: evidence and the fix loop

Writing code has become cheap; knowing it is correct is the bottleneck. An agent that can't verify its output is guessing, and the guess is then verified by a human reading diffs: the slowest, most expensive loop there is. An agent that can run a check will change, run, read, fix and repeat until the check passes, before a human sees anything. A better feedback loop beats a slightly better model. (Adapted from Addy Osmani, *Agentic Verification*, 2026.)

The human's job shifts from reading every line to **defining what success looks like** and **reviewing evidence**.

## The evidence ladder

Rank every claim by the strongest evidence behind it, and say which rung it stands on.

| Rung | Evidence | Example |
|---|---|---|
| 1 (strongest) | Observed in the running system | E2E flow passed against a local/staging stack; metric moved on a canary; request replayed and response captured |
| 2 | Property or differential check | 10,000 generated inputs held the invariant; old vs new outputs matched on sampled traffic |
| 3 | Targeted test, red then green | New test failed on the old code, passes on the new |
| 4 | Static checks | Type checker, linter, schema diff, SAST |
| 5 | Code reading | "The guard on line 42 prevents it" |
| 6 (none) | Assertion | "This should work", "I've fixed it", "looks good" |

Rung 6 is never accepted as "done". Rung 5 is acceptable for an audit finding only when marked `inferred, not observed`.

## Write the check before the code

Before changing anything, restate the success criteria in your own words and turn them into something a machine can run:

- **An E2E flow** for user-visible behaviour: what a real user or client does, and what they see.
- **A property** for rules that must never break.
- **A differential comparison** when replacing or refactoring a system: the old system is the oracle.
- **A reproduction** for a bug: the smallest test or script that fails because of it.
- **A command with an expected output** for operational work: `curl` + expected status/body, a query + expected count, a deploy + expected metric.

"Implement this feature" is too vague to chase. "Make this E2E test pass" is a target an agent can pursue on its own.

## The fix loop

```
restate criteria → write check → run: RED (proves the check sees the problem)
      ↓
   change code → run check → read output ─┐
      ↑                                   │ still red
      └───────────────────────────────────┘
      ↓ green
run wider suite (regressions) → run heavy checks (E2E/differential) → report evidence
```

1. **Restate** what done means; flag anything ambiguous before coding.
2. **Red:** run the new check and show it fails for the right reason. A check that never failed proves nothing.
3. **Change** the smallest thing that could make it pass.
4. **Green:** run the check; read the actual output, don't assume.
5. **Widen:** run the related suite, then the full fast suite, then type/lint, then the heavy E2E/differential checks before integrating.
6. **Report** the evidence (format below).
7. **Repeat** for the next finding. Fix BLOCKERs first, then MAJORs.

**Stop conditions:**
- **Done:** every BLOCKER/MAJOR in scope has green evidence at rung 3 or better, and the wider suite is green.
- **Blocked:** after a few genuinely different attempts (not reruns), or when the check needs something unavailable (credentials, a device, a production-only condition, a product decision), stop and report: what was tried, the evidence gathered, the blocker, and the input needed. Don't loop forever and don't declare success.

## Kinds of checks

### End-to-end tests: the ground truth
If you could keep only one kind, keep E2E: it does what a real user does and sees only what they see. A mock-based unit test can pass while the feature is broken because the code and the test share the same misunderstanding; an E2E test is very hard to fool.
- Cover a small set of meaningful flows, not every path.
- Failures must explain themselves: which step failed, a screenshot or trace, the response body. "Timeout after 30s" teaches the agent nothing.
- Give the agent hands and eyes on the running system: a maintained script/CLI to launch, drive and observe the app (browser automation, simulator, API harness), plus a **feature map**: a user-POV inventory of features, how a user reaches them, selectors/shortcuts, expected outcomes and gotchas.

### Property-based tests: what must never happen
Example tests say what should happen; properties say what must not. A generator (fast-check, Hypothesis, proptest, jqwik, glados for Dart…) throws thousands of inputs at a rule and shrinks a failure to the minimal case. Properties defend against the agent choosing examples that fit its own logic.

Common properties:
- **Round-trip:** `decode(encode(x)) == x`; parse then serialise yields the original.
- **Invariants:** sorting keeps the same elements; a balance never goes negative; money in = money out; cart total = sum of line items.
- **Idempotency:** applying a migration, normalisation or retry twice equals applying it once.
- **Equivalence:** the optimised function equals the simple correct one.

Start small: one pure function (parser, formatter, price calculation), the property in plain English first, save every shrunk failure as a regression test. Ask the agent for properties, not examples.

### Differential tests: the old system is the oracle
For rewrites, migrations and refactors, run old and new side by side on the same inputs (generated, sampled from real traffic, or both). Every mismatch is either a bug or an intended change.
- Normalise what doesn't matter (timestamps, IDs, ordering without meaning) so the diff isn't drowned in noise.
- Keep an **approved-differences list**, each with a reason, so "different" never quietly becomes acceptable.
- Finish the migration: the harness is what gives you the confidence to delete the old system. Running both forever is twice the work.

### Models for the hairiest parts
For concurrency, replication, locking and complex state machines, a small formal model (TLA+, Alloy, Lean, or a model-based property test) can find counterexamples that tests won't: build the model, find a counterexample, reproduce it in code, fix.

### Operational checks
Load tests for capacity claims (Little/Kingman), chaos or game days for resilience claims, canary analysis for release claims, a restore drill for backup claims. "We have backups" is rung 6 until a restore has been done.

## What to test, at which level

The level is decided by **what can break**, not by fashion. A 70/20/10 pyramid and a "test trophy" are both fine; picking the wrong level is not.

| What can break | Cheapest level that catches it | Notes |
|---|---|---|
| Pure logic: pricing, parsing, formatting, state transitions | Unit | Fast, deterministic, no I/O. The default place for new tests |
| Input validation, serialisation, boundary conversion | Unit + one integration through the real boundary | Test the parser with the payload a client really sends |
| Query, constraint, transaction, index, cascade | **Integration against the real database** | An in-memory or mocked DB has different constraints, locking and type behaviour. It cannot prove a unique index works |
| HTTP handler: routing, auth middleware, status codes | Handler test with the real router and middleware attached | Separate from the unit under it; the bug is often in the wiring |
| Money, permissions, tenant isolation, destructive actions | E2E, or a contract test with the oldest client | These are the paths where "it passed" must mean a real user did the thing |
| Rendering, forms, states (empty/error/loading) | Component test + one E2E happy path | Assert what the user sees, not internal props |
| A third party's API | Contract test against recorded fixtures, plus one live smoke | Fixtures are a lie that stops being a lie only when refreshed |
| A migration | Apply it against a copy with data, then run the app's own reads | Test the upgrade path, not just a fresh schema |
| A refactor or rewrite | Differential test (`patterns.md`, above) | The old implementation is the oracle |

## Test data and doubles

- **Mock what you don't own** (payment gateway, mailer, external HTTP). Do not mock the thing under test, the query builder, or the framework: the test then verifies the mock.
- **Fake the clock and the seed**, not the logic: `freeze_time`, injected `now()`, seeded randomness. Otherwise a test passes until it runs at 23:59 on the last day of the month.
- **Factories, not fixtures**: build the minimum valid record per test with named overrides. One shared mutable fixture couples every test to it.
- **Isolate**: transaction rollback per test, unique data per test, random ordering tolerated. A suite that depends on execution order is a suite that fails in CI at 3 a.m.
- **One fixture per meaning**: "a paid order" is one factory call, not five lines copied into six files.
- **Every bug fix gets a regression test** named after the bug, and it must fail before the fix.

## Coverage and what not to test

- Line coverage is a floor, not a goal. Branch coverage on money, auth and state machines is what matters; 100% coverage of nothing asserted is decoration.
- Untested code is unknown code. If a path has no test and no observed run, say so rather than implying it works.
- Do not test: framework behaviour, getters/setters, the standard library, third-party internals, or private methods you'd have to reach through reflection.
- Do not assert implementation details (call order of internal helpers, exact SQL strings) unless they are the contract; they turn every refactor into a test rewrite.
- If the project has no tests at all, write three: the money path, the auth path, and the flow that scares you most.

## Make the loop fast and deterministic

The agent learns from the incentives of its loop. If a failing test sometimes passes on rerun, it learns to rerun instead of fix. If the suite takes 15 minutes, it runs it less, batches more changes, and loses the ability to tell which change broke what. Both degrade output without any visible failure.

- The inner loop runs every cycle: subsecond to seconds for the focused check. One easy-to-find command, with quiet flags.
- Deterministic: seeded randomness, frozen clocks, controlled network, isolated state. A red result means the code is broken.
- Flaky tests leave the main suite immediately, with an owner. A flaky test is worse than no test: it breaks trust in every other result.
- Output is short and specific about what failed; don't print pages about what passed.
- Fast checks first; heavy E2E and differential runs before integration.
- Treat test infrastructure as a dependency of every task; improving it compounds.

## Is the check itself any good?

Generated tests are artifacts that need scrutiny.
- **Does it distinguish correct from plausibly incorrect?** Break the code on purpose (flip a condition, drop a guard, return early) and confirm the test fails. If it still passes, it tests nothing.
- **Does it assert outcomes,** not just that code ran without throwing? Assertion-free and snapshot-everything tests are Goodhart for coverage.
- **Who wrote it?** If the same agent wrote the feature and the test that defines done, they can share a misunderstanding. Mitigate with E2E/properties/differential checks, tests written from the spec before the code, or a fresh-context reviewer.
- **Does it fail for the right reason** in the red step (the bug), not for an unrelated one (a typo, a missing fixture)?

## Gaming the loop (always a finding)

- Rerunning a red check until it passes.
- Skipping, deleting, `xfail`-ing or weakening tests; lowering coverage or lint thresholds.
- Adding `@ts-ignore`, `eslint-disable`, `noqa`, `# type: ignore`, `@SuppressWarnings` to get green.
- Catching and swallowing exceptions, or special-casing the test input in production code.
- Mocking the thing under test.
- Claiming a check passed without showing its output.

## Evidence report format

```
Finding: [MAJOR] Retry without idempotency key — PaymentService.php:142
Check:   tests/Feature/PaymentRetryTest.php::test_retry_after_timeout_charges_once
Red:     FAILED — expected 1 charge, got 2   (on commit abc123, before fix)
Green:   PASSED                               (on commit def456)
Wider:   php artisan test → 412 passed, 0 failed; phpstan level 6 → 0 errors
Rung:    3 (targeted test). E2E against staging: not run — needs sandbox gateway credentials.
```

## Make taste compound

When the agent (or a human) gets something wrong, encode the lesson once so it can't happen twice: a lint rule, a test, a property, a pre-commit hook, a CI check, a line in `AGENTS.md`/the skill's checklist. A human still owns what ships, but reviews evidence, not just diffs.

## Questions the user should ask the agent

- "What exactly will prove this is done? Write that check first."
- "Show me the red run before the fix."
- "Does this test fail if I break the code?"
- "Which rung of evidence is this claim on?"
- "What did you run, and what was the output?"
- "What didn't you verify, and why?"
