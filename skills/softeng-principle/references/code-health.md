# Code health: complexity, simplicity, readability

Complexity is anything about the structure of a system that makes it hard to understand and modify (Ousterhout). It shows up as three symptoms: **change amplification** (a simple change touches many places), **cognitive load** (how much a reader must know to make a change), and **unknown unknowns** (it isn't obvious what must change, or what will break). Unknown unknowns are the worst.

Its two causes are **dependencies** (code that can't be understood or changed in isolation) and **obscurity** (important information isn't obvious).

## Measuring without fooling yourself

- Count **concepts a reader must hold** to follow a change: types, modes, flags, layers, side effects. A refactor that leaves this count unchanged isn't simpler.
- **Change amplification test:** pick a plausible next change (new payment method, new field, new platform). How many files and modules does it touch?
- Tools give signals, not verdicts: cyclomatic/cognitive complexity per function, file churn × complexity (hotspots), coupling between modules, duplicated blocks. A hotspot (high churn and high complexity) is where simplification pays.
- **Misuse:** line count as the measure. A one-line nested ternary is not simpler than a five-line `if`.

## Simplicity rules

- **Delete before you abstract.** Prefer the restructuring that makes whole branches, modes or layers disappear over one that re-centralises the same logic.
- **Deep over shallow.** Merge pass-through layers. A wrapper must add something: a simpler interface, a hidden decision, a policy.
- **Define errors out of existence** (Ousterhout): design APIs so the error case can't arise (e.g. `delete` of a missing item succeeds; a slice past the end returns empty). Fewer exceptions means fewer handlers.
- **Different layer, different abstraction.** If adjacent layers have the same abstraction, one of them is probably a pass-through.
- **General-purpose interface, specific use.** Somewhat general-purpose modules are often simpler than special-purpose ones, as long as they don't grow knobs for every caller.
- **Push special cases to the edges.** Keep the core path uniform; handle the odd cases at input/output boundaries.
- **One concept, one place.** A new conditional bolted onto an unrelated flow is a design smell: give the logic its own helper, state or policy.
- **Repeated conditionals on the same shape** (`if type == A … elif type == B` in five places) signal a missing model or dispatcher.
- **Make invariants explicit.** Question gratuitous `any`, optional fields, casts and silent fallbacks that paper over an unclear invariant; making the boundary explicit often simplifies the surrounding control flow.
- **Chesterton first.** Before removing something odd, find out why it exists (`git blame`, tests, traffic).
- **Rule of 500** (adapted from addyosmani/agent-skills): if a mechanical refactor touches more than ~500 lines, use a codemod/AST transform/scripted edit instead of hand edits.
- **Separate refactor from behaviour change.** Different commits, ideally different reviews.

## Readability

### Names
- A name states *what* it is or does, at the caller's level of abstraction: `chargeCustomer`, not `doPayment2` or `handle`.
- Booleans read as predicates: `isExpired`, `hasAccess`. Avoid negatives: `isEnabled`, not `isNotDisabled`.
- Units in names when types don't carry them: `timeoutMs`, `amountMinor`, `sizeBytes`.
- **One term per concept** across code, API, database and UI. If the domain says "booking", the code doesn't say "order" in one module and "reservation" in another.
- Use the domain's language (ubiquitous language). Translate external vocabularies at the boundary.
- A name that is hard to pick usually means the thing does more than one job.

### Functions and flow
- One level of abstraction per function. Orchestration reads like a summary; details live one call below.
- Guard clauses over deep nesting. Keep the happy path at the left margin.
- Avoid flag arguments that switch behaviour (`render(true)`); split the function or use a named option.
- Pure where possible; side effects visible in the name and signature.
- Short is a consequence, not a goal. A 40-line function that reads top to bottom beats eight 5-line functions the reader must jump between (conjoined methods).

### Comments
- Comment the **why**, the non-obvious constraint, the rejected alternative, the link to the incident or ticket.
- Interface comments say what a caller needs: behaviour, units, errors, thread-safety; not the implementation.
- Delete comments that restate code, commented-out code, and `// removed` markers. Git remembers.

### Tests as documentation
- Test names describe behaviour: `rejects_refund_above_captured_amount`, not `testRefund3`.
- DAMP over DRY in tests: each test readable on its own, even at the cost of some repetition.
- Assert on outcomes the user or caller sees, not on private calls (mock-heavy tests lock in implementation).

## Common code smells (Fowler) worth naming in findings

Mysterious name · duplicated code · long function · long parameter list · global/mutable shared data · divergent change (one module changes for many reasons) · shotgun surgery (one change touches many modules) · feature envy (method uses another object's data more than its own) · data clumps · primitive obsession (strings for money, IDs, states) · repeated switches · speculative generality · temporary field · message chains · middle man · insider trading (modules knowing each other's internals) · large class · refused bequest · comments used as deodorant.

## Readability and complexity: misuse to avoid

- Renaming to personal taste instead of project convention. Follow the codebase; propose a convention change separately.
- "Clean code" splitting that produces shallow modules and conjoined methods.
- Abstracting at the second occurrence. Wait for the third (Rule of Three).
- Removing error handling "to make it cleaner".
- Simplifying code you don't understand, or code outside the task's scope.
- Simplification that requires changing tests to pass: you probably changed behaviour.
