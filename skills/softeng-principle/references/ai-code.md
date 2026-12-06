# Agent-generated code

Code written by an agent is not worse because a model wrote it. It fails in **specific, repeatable shapes**: plausible at a glance, stylistically confident, never re-read by whoever shipped it, and regenerated rather than repaired. Knowing the shapes turns "this feels off" into a five-minute check.

Audit the boundaries first (request → handler → data), not the prose in between. Generated code usually looks fine in the middle and is missing something at an edge.

## The shapes

| # | Shape | Looks like | Confirm it in | Fix |
|---|---|---|---|---|
| 1 | **Missing ownership check** | `GET /orders/42` or `?userId=7` returns the row without checking the session | The handler: is the id taken from the request or from the authenticated principal? | Authorise per object on the server, in one place |
| 2 | **Client-side-only rules** | Plan limits, roles, prices computed in the browser | Search the server for the same rule; grep the constant | Re-enforce on the server; the client copy is UI only |
| 3 | **Swallowed failure** | `catch {}`, `except: pass`, `.catch(() => {})`, `if err != nil { return nil }` | Every catch block and its `return` | Propagate, log with context, or make the swallow deliberate and commented |
| 4 | **Retry without idempotency** | `for i := range 3 { … }` around a charge, email, or webhook call | Client retry + no idempotency key + no unique constraint | Idempotency key, unique constraint, at-most-once side effect |
| 5 | **Duplicated feature** | Two or three save/login/upload handlers, one copy fixed | Grep for the route path, the table name, the function verb | Delete the extras, or make the rest call the one implementation |
| 6 | **Unbounded query** | `findAll()`, `SELECT *`, filtering and sorting in JS | The list endpoint for `LIMIT`, the render for a loop of queries | Bound it, index it, paginate it (`data-model.md`) |
| 7 | **Type escapes** | `any`, `as unknown as`, `# type: ignore`, `!`, `interface{}` | Count them; each one is where the compiler stopped checking | Type the boundary payload; cast once, narrowly, with a comment |
| 8 | **Tautological tests** | Test asserts the mock was called; snapshot regenerated until green; nothing asserted on the result | Read the assertions, not the test names | One real assertion per behaviour, at least one that fails when the code breaks |
| 9 | **Dead scaffolding** | Unused imports and helpers, an abandoned second implementation, flags for features that shipped, TODO comments carrying rules | `git log` + grep for usages | Delete; an unused path is a future bug with no owner |
| 10 | **Prompt-only rules** | Business behaviour exists because the prompt said so: no file, no test, no constant | Ask "where is this rule written down?" | Put it in code, a constraint, or a test |
| 11 | **Over-abstraction for one caller** | A 40-line config object, plugin registry or factory for a single boolean | Count call sites | Inline it until a second caller exists (Gall, YAGNI) |
| 12 | **Hallucinated API** | An import, method or option that does not exist in that version; code that never runs | Run it, or check the installed version's docs | Pin the version, fix the call, add the failing test |
| 13 | **Inconsistent duplicates** | Auth in two styles from two sessions; two HTTP clients; two date libraries | Grep for the pattern; count variants | Pick one, migrate the rest, note it |
| 14 | **Secrets in client or repo** | Key in the bundle, `.env` committed, token in a log line | Search the built output, not the source | Move server-side, rotate the key, add `.gitignore` and a check |
| 15 | **Fake success** | Mock/fixture reachable from the production path; default `[]` returned on error so the UI "works" | Trace the import graph of the failing branch | Fail loudly in production paths, mocks only in tests |

## Confirming a finding without reading everything

1. **Follow one request** end to end: route definition → handler → validation → authorisation → data access → response. Most real findings live in the two gaps: before validation, and before authorisation.
2. **Grep for the risky primitives**: `catch`, `SELECT *`, `findAll`, `any`, `dangerouslySetInnerHTML`, `eval`, `exec`, `http://`, `localhost`, `TODO`, `FIXME`, `console.log`, `.env`.
3. **Check the database constraints**, not the code's promises: unique indexes, foreign keys, `NOT NULL` (`data-model.md`).
4. **Run it.** Open two accounts and try to read each other's data; submit the form twice; break the network. Runtime evidence beats reading (`verification.md`). Do not audit generated code from memory.
5. **Ask "what happens if this returns garbage / times out / returns twice?"** for each external dependency. Generated code almost always assumes success.

## Working with generated codebases

- **Read before merge.** A diff nobody read is not a change, it is an incident waiting for a date. Reviewing 30 lines takes a minute; debugging the missing authorisation takes a weekend.
- **Stabilise before adding features.** First constraints, indexes, tests on the money and auth paths. Then the next screen. Feature work on an unprotected foundation multiplies the holes.
- **One prompt, one change.** Mixed refactor + behaviour change cannot be reviewed or reverted (see *Rules* in `SKILL.md`).
- **Regenerate less, repair more.** Re-asking the agent for the whole file loses the fix you just made; make the targeted change, keep the test.
- **Write the check first** when behaviour is unclear. A failing test is a better spec for the next prompt than a paragraph of instructions.
- **Encode recurring findings once**: a lint rule, a constraint, a test, a line in `AGENTS.md` (`verification.md`, "make taste compound").

## Prompt hygiene that prevents the shapes

- State the invariant, not the vibe: "a user must never see another user's rows" beats "make it secure".
- Ask for the smallest change and the check that proves it, then make the agent show the output.
- Demand the diff, not a summary. Summaries hide the swallow.
- Name the boundary you care about: money, auth, delete, upload, external calls.
- When the agent says "done", ask which command proved it. No output, no done (`verification.md`).

## Misuse to avoid

- Rewriting a working generated codebase to match personal taste while the authorisation hole stays open.
- Treating "the tests pass" as verification when the tests assert mocks.
- Adding a second abstraction layer on top of unread generated code; complexity compounds with ignorance.
- Blaming the model. The shapes are predictable, which means they are checkable, which means they are the reviewer's job.
