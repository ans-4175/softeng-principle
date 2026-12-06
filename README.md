# softeng-principle

> *"It worked in the demo."* — every app, right up until it met a real user

An agent skill that reviews your engineering work like a senior staff engineer would. Every opinion names the law behind it, and nothing counts as done until a check has been run and its output shown.

Give it a diff, a service, a migration plan, a CI pipeline, a postmortem, or the payment flow that "only double-charges sometimes". It tells you what's broken, why, what to change, and **how to prove the fix**. Less "this feels off", more "Fallacies #1 + idempotency, BLOCKER, here's the test that fails today".

**Built the app with an AI agent and can't read the code?** Same skill, different output mode — jump to [If you don't read code](#if-you-dont-read-code).

## What it's for

- **Code:** correctness, security, complexity and simplicity, readability
- **Systems:** APIs and contracts, distributed backends, data consistency, performance
- **Mobile:** threads and frames, lifecycle, offline, store releases, old app versions in the field
- **Delivery and operations:** CI/CD, review, release, observability, SLOs, incidents, team ownership

## Three modes

| Mode | When you're thinking… | You get |
|---|---|---|
| **GUIDE** | "I need to design this" | A short design doc: structure, contracts, states, failure modes, rollout, and the checks that define done, each choice tagged with its principle |
| **AUDIT** | "Something's wrong" / "review this" | Findings ranked **BLOCKER → MAJOR → MINOR → NIT**, each with principle, location, evidence, fix and the check that verifies it |
| **DECIDE** | "Postgres or Mongo? Monorepo? Fight." | Trade-offs named by law, one-way vs two-way door, a scored comparison, **one** recommendation, and the cheapest way to validate it |

Every mode runs on the same **verification loop**: write the check first → show it red → fix → show it green → run the wider suite → report the evidence. Stop when it's proven, or stop and say what's blocking.

```
/softeng-principle audit the payment retry flow in app/Services/PaymentService.php
/softeng-principle audit security + complexity + readability of this MR diff
/softeng-principle decide: outbox pattern or direct publish for order events?
/softeng-principle guide: offline-first booking sync for the Flutter app
/softeng-principle audit our release process: PR → review → staging → manual QA → deploy
```

## If you don't read code

You shipped something with an AI agent, it has real users, and you have no idea whether the login page is actually checking who owns what. The agent wrote it, you pushed it live, and neither of you can explain line 412. You are not looking for a lecture on Parnas. You want to know **what to fix next, and whether it is safe to keep going.**

The skill switches presentation, not standards:

- **Verdict first:** `SAFE TO SHIP` / `FIX ONE THING FIRST` / `STOP — this can lose data` / `CAN'T TELL YET`, before any analysis
- **Plain language first, principle in brackets second** — "anyone can read other people's invoices by changing the number in the URL (Saltzer–Schroeder)"
- **Five findings maximum**, ordered by what actually hurts someone, each ending in one next action with an effort tag: `5 min`, `1 hour`, `needs a decision`
- **A 30-minute triage** for "just look at it": secrets → authorization → money path → data loss → input → errors → dependencies → performance cliffs → rollback, each marked `pass` / `fail` / `can't tell`
- **The AI-code suspects**, named by shape rather than vibe: missing ownership check, rules enforced only in the browser, swallowed errors, retries without idempotency, the same feature duplicated three times with one copy fixed, unbounded queries, `any` hiding the bug, tests that only assert mocks

```
/softeng-principle is this safe to ship? we just got our first 50 users
/softeng-principle why does the invoice list take 12 seconds?
/softeng-principle I asked AI to build auth. check that users can't see each other's data
/softeng-principle clean up this codebase, it grew by vibe and nobody can read it
/softeng-principle we charge credits, and one user got charged twice. help
```

The point is not that the agent has opinions. The point is that it has to **name the law, point at the line, and show the check**. You keep the decision; it provides the evidence.

## The usual suspects

Hyrum · Conway · Gall · Tesler/Brooks (essential vs accidental) · Parnas · Chesterton · Postel (with RFC 9413) · Lehman · Fallacies of Distributed Computing · PACELC · Little · Kingman · Amdahl · Tail at Scale · Knuth (the full quote) · SRE error budgets · Cook · Nygard · DORA (all five) · Theory of Constraints · Goodhart · Saltzer & Schroeder · Kerckhoffs · OWASP · one-way/two-way doors

It applies only the 2–5 that fit your problem.

## Install

**Lazy mode: let your agent do it.** Paste this into Claude Code, Codex, pi, or whatever agent you're using:

```text
Install the softeng-principle skill from https://github.com/ans-4175/softeng-principle.
Read its README first. Use `npx skills add ans-4175/softeng-principle` if Node is available,
otherwise run the curl one-liner from the README. Don't overwrite any existing skill folder.
Afterwards, confirm where SKILL.md landed and tell me to restart the session and run /softeng-principle.
```

**One command, via [skills.sh](https://skills.sh)** (needs Node)
```bash
npx skills add ans-4175/softeng-principle
```

**One command, no Node, no clone**
```bash
curl -fsSL https://raw.githubusercontent.com/ans-4175/softeng-principle/main/install.sh | bash
# changed your mind:
curl -fsSL https://raw.githubusercontent.com/ans-4175/softeng-principle/main/install.sh | bash -s -- --uninstall
```

**Clone it if you plan to tinker**
```bash
git clone https://github.com/ans-4175/softeng-principle ~/workspaces/softeng-principle
cd ~/workspaces/softeng-principle
./install.sh             # symlink: edit the repo, the agent sees it immediately
./install.sh --copy      # copy, for machines where the repo won't stay
./install.sh --uninstall # remove what it installed
```

`install.sh` installs into `~/.agents/skills`, `~/.claude/skills` and `$CLAUDE_CONFIG_DIR/skills` (if set). It never overwrites a folder it didn't create.

**It speaks only when spoken to.** The skill sets `disable-model-invocation: true`, so it stays out of your context until you type `/softeng-principle`. To let your agent call it on its own, delete that line from `SKILL.md`.

## What's inside

```
skills/softeng-principle/
  SKILL.md                    modes, how to pick a law, finding format, verification loop
  references/
    laws.md                   the laws, how to apply them, and how people misuse them
    heuristics.md             audit lenses, Ousterhout red flags, Nygard antipatterns, severity, checklist
    code-health.md            complexity, simplicity, readability, naming, smells
    security.md               trust boundaries, STRIDE, Saltzer-Schroeder, OWASP 2025, mobile security
    patterns.md               timeouts, retries, idempotency, consistency, errors, caching, flags, migrations
    states-failures.md        state machines, failure-mode coverage, FMEA-lite
    contracts.md              endpoint design, errors, idempotency, breaking changes, webhooks, events
    operability.md            SLIs/SLOs, golden signals, RED/USE, logs, alerts, runbooks
    delivery-flow.md          Three Ways, DORA, value stream, CI/CD, review, release, incidents, teams
    mobile.md                 frames, lifecycle, offline, staged release, version gates, vitals
    verification.md           evidence ladder, which test at which level, doubles, data, fix loop
    vibecoder.md              plain-language contract, 30-minute triage, AI-code failure shapes
    ai-code.md                agent-generated code: the 15 shapes, how to confirm and fix each
    data-model.md             schema, indexes, queries, transactions, deletion, multi-tenancy
    frontend.md               client state, fetching, forms, XSS, browser auth, performance
```

`SKILL.md` stays small; the agent opens a reference only when the task needs it.

## Credits

Structure modelled on [interaction-design-skills](https://github.com/ans-4175/interaction-design-skills). Portions adapted from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT) and Addy Osmani's [*Agentic Verification*](https://addyo.substack.com/p/agentic-verification). Full list in [`SOURCES.md`](skills/softeng-principle/references/SOURCES.md).

## License

MIT. Use it, fork it, and please put a timeout on that HTTP call. See [LICENSE](LICENSE).
