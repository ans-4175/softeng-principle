# Delivery flow: pipelines, review, release, incidents, teams

This file covers the system that delivers software: people, queues, pipelines and handoffs. It plays the role that the service blueprint plays for human processes. The laws still apply; translate "request" into "change", "server" into "reviewer" or "pipeline stage".

## The Three Ways (Gene Kim)
1. **Flow:** make work move fast left to right; small batches, visible WIP, no handoff queues.
2. **Feedback:** fast, amplified feedback right to left; tests, telemetry, review, users.
3. **Continual learning:** experimentation, blameless learning from failure, practice (game days).

## DORA software delivery metrics (five)
- **Throughput:** change lead time (commit → production), deployment frequency, failed deployment recovery time.
- **Instability:** change fail rate (deploys needing immediate intervention), deployment rework rate (unplanned deploys caused by incidents).
- DORA research: speed and stability move together; top performers do well on all five.
- Pitfalls DORA itself lists: setting the metrics as targets (Goodhart), one metric to rule them all, comparing across unrelated teams. Measure per service, over time.
- Note: MTTR was replaced by failed deployment recovery time; don't cite the old four keys as current.

## Value stream map (the delivery blueprint)
Map **one change** from idea to production. Columns are steps: write → open PR → wait for review → review → CI → merge → wait for release → deploy → verify. For each step record **touch time**, **wait time**, **owner** and **% complete and accurate** (how often the next step sends it back).

Reading it for problems:
- Wait time ≫ touch time: a queue. Apply Little (reduce WIP) and Kingman (a reviewer at 95% utilisation means long waits).
- The step where work waits longest is the constraint (Theory of Constraints). Fix that one first.
- Low % complete and accurate: rework loops; move the check earlier (shift left).
- Handoffs between teams (dev → QA → ops → release manager): each adds waiting, context loss and "who owns this?" Prefer one team owning the change to production.
- Manual steps that scale with change count: toil; automate.

## CI/CD pipeline rules
- **Fast first, thorough later:** lint/types/unit (minutes) → integration → E2E/differential before merge or deploy. The inner loop must be fast enough that engineers and agents run it every change.
- **Deterministic:** a red build means the code is broken. Quarantine flaky tests immediately with an owner; never "just re-run".
- **Build once, promote the same artifact** through environments; config differs, binary doesn't.
- **Every merge to main is releasable.** Unfinished work hides behind flags, not branches (trunk-based development).
- **Supply chain:** pinned dependencies and CI actions, lockfiles, signed artifacts/provenance, least-privileged CI credentials.
- **Never silence a check to get green:** skipped tests, lowered thresholds, added suppressions are findings.

## Code review
- Review for code health: approve a change that clearly improves the codebase even if it isn't how you'd write it.
- Small changes (~100 lines is a good target), one purpose each; refactors separate from behaviour changes.
- Review the tests first: do they prove the claimed behaviour?
- Label comments: required, **Nit:**, **Optional:**, **FYI** (adapted from addyosmani/agent-skills) so authors know what blocks.
- Review latency is a queue: a target such as "first response within one working day" keeps lead time down.
- Push style debates to formatters and linters (Law of Triviality).

## Release
- Staged rollout: internal → canary (1–5%) → progressive → 100%, with rollback thresholds decided **before** the rollout (error rate, latency, business metric).
- Error budget as a release gate: budget burnt → reliability work before features.
- Rollback must be one command and tested; when rollback is impossible (data migrations, mobile binaries), roll forward behind flags.
- Deploys are observable: deploy markers on dashboards, version in logs.

## Incidents and postmortems
- **Roles:** incident commander (coordinates, decides), operations lead (hands on keyboard), communications lead (updates stakeholders). One person can't do all three well.
- **Mitigate first:** rollback, flag off, failover, shed load. Diagnose after users are safe.
- **Blameless postmortem** (Just Culture): describe what people knew and saw at the time; no hindsight judgement (Cook #8). List contributing factors, not one root cause (Cook #7).
- Actions: few, owned, dated, and in more than one layer (prevent, detect, mitigate). Track completion; an action list nobody finishes is theatre.
- Review postmortems for patterns across incidents; the same contributing factor three times is an architectural finding.

## Teams and ownership
- Every service, queue, cron job, alert and dashboard has one owning team (not a person, not "everyone").
- Team boundaries match service boundaries (Conway). A change that always needs three teams is an architecture finding.
- Watch cognitive load per team: number of services, domains, tools and on-call surfaces.
- Bus factor ≥ 2 for anything critical: runbooks, pairing, second reviewer.
- On-call is sustainable: page volume reviewed, follow-the-sun or rotation, time for toil reduction.

## Culture (Westrum)
Generative cultures (information flows, messengers aren't punished, failure leads to inquiry) predict delivery performance. Check that reporting a problem, a near miss or a mistake is rewarded, not punished; otherwise every other signal in this file is distorted.

## Output for an AUDIT of a delivery process
1. The scenario and scope in one line ("a one-line bugfix from PR to production in service X").
2. A compact value stream table (current state) with touch/wait time and owner per step. Mark assumptions.
3. Findings in the standard format; location is the step, e.g. `Step 3 · Review queue`.
4. The top 3 changes ranked by lead-time or stability impact against effort, including at least one quick win that needs no new tooling.
