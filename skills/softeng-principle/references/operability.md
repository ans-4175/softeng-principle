# Operability: signals, SLOs, alerts, runbooks

Operability closes Norman's two gulfs for the operator: **evaluation** ("what is happening?") and **execution** ("what can I safely do about it?"). This file is to operators what information design is to end users.

## Start from "working"
Before instrumenting, write what "working" means for users of this service, as SLIs:
- **Availability:** proportion of valid requests served successfully.
- **Latency:** proportion of requests faster than a threshold (use percentiles: p95/p99), not the mean.
- **Freshness / correctness / durability** for pipelines and data: age of the newest processed record, proportion of records processed correctly.

Then set an SLO per SLI (e.g. 99.5% of checkout requests succeed over 28 days) and an error budget policy: what the team does when the budget is burnt.

## Pick the signal for the question

| Question | Signal |
|---|---|
| Is the user-facing service healthy? | **Golden signals**: latency, traffic, errors, saturation |
| Is this request-driven service healthy? | **RED**: rate, errors, duration (per endpoint) |
| Is this resource the bottleneck? | **USE**: utilisation, saturation, errors (per CPU, disk, pool, queue) |
| What happened to this one request? | Distributed trace + logs joined by trace/correlation ID |
| What changed? | Deploy markers, config/flag change events, audit log |
| Is the queue keeping up? | Age of oldest message, not only depth (Little) |

## Structured logging
- Machine-parseable (JSON or key=value), one event per line, consistent field names across services: `ts`, `level`, `service`, `env`, `version`, `trace_id`, `request_id`, `user_id` (pseudonymous), `event`, `duration_ms`, `error.code`.
- Log **events with context**, not narration: `payment.capture.failed provider=x code=card_declined order_id=…` beats `"Something went wrong in capture"`.
- Levels mean something: ERROR = needs a human eventually; WARN = degraded but handled; INFO = business events; DEBUG = off in production by default.
- **Never log** secrets, tokens, passwords, OTPs, full card numbers, or unnecessary PII. Redact at the logger, not by convention.
- Log the decision at boundaries (request in/out, external call result, state transition), not every line.

## Metrics
- Counters for events, histograms for durations and sizes (so percentiles can be computed), gauges for current levels.
- Watch label cardinality: user ID or full URL as a label explodes storage. Use route templates (`/orders/{id}`).
- Business metrics are first-class: orders placed, payments captured, bookings confirmed. They catch failures that technical metrics miss.

## Tracing
- Propagate context (W3C `traceparent`) across HTTP, queues and background jobs.
- Span every remote call and significant internal step; record errors and retries on spans.
- Sample with intent: keep all errors and slow requests, sample the rest.

## Alerting (design for the human at 3 a.m.)
- **Alert on symptoms users feel** (SLO burn rate, error rate, latency), not on causes (CPU 80%, one pod restarted). Causes go on dashboards.
- **Burn-rate alerts** on the error budget: fast burn pages, slow burn tickets.
- Every page is **actionable, urgent and real**. If the response is "wait and see", it isn't a page.
- Every alert links a **runbook**. Alert fatigue is von Restorff in reverse: when everything is red, nothing stands out.
- Review alerts after each on-call shift: delete or demote the ones nobody acted on.

## Dashboards (information design for operators)
- One overview per service answering "is it healthy?" in five seconds: SLIs vs SLO, traffic, error rate, latency p50/p95/p99, saturation of the known bottleneck, recent deploys/flag changes overlaid.
- Drill-down dashboards per dependency below it. Same units, same time range, consistent colours.
- Title states the takeaway or the question; no 40-panel walls.

## Runbooks
Each runbook answers, in order: what this alert means for users · how to confirm it (links, queries) · immediate mitigations (rollback, flag off, scale, failover) with exact commands · who to escalate to · how to verify recovery. Mitigate first, diagnose later.

## Operability checklist for a change
- Which SLI does it affect, and will a regression show up on it?
- Can a bad version be turned off (flag) or rolled back within minutes? Has that path been exercised?
- New dependency → timeout, breaker, metrics and an alert on its error rate?
- New queue/job → age-of-oldest metric, DLQ, owner?
- New log fields → no secrets or PII?
- Telemetry verified: did you see the new metric/log/trace actually emitted in a real run?
