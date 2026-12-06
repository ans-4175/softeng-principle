# Contracts and compatibility

A contract is everything a consumer can observe: endpoints, fields, types, nullability, defaults, ordering, error codes and texts, status codes, timing, rate limits, event shapes, file formats (Hyrum). Contracts exist between services, between backend and mobile/web clients, between modules, and with partners.

## Design rules
- **Contract first.** Write the interface (OpenAPI, GraphQL schema, protobuf, TypeScript types) before the implementation; review it like code.
- **Expose less.** Every field is a commitment. Don't return internal IDs, DB column names, or fields "in case someone needs them".
- **One error shape** everywhere: stable machine code, human message, correlation ID, optional details. Status codes used consistently (400 malformed, 401 unauthenticated, 403 unauthorised, 404 not found, 409 conflict, 422 semantically invalid, 429 rate limited, 5xx server).
- **Validate at the boundary**, then let internal code trust typed values. Third-party responses are untrusted input too.
- **Explicit over implicit:** pagination limits, sort order, time zones (ISO 8601 with offset or UTC), money as integer minor units plus currency, IDs as opaque strings.
- **Idempotency** is part of the contract for every unsafe operation clients may retry (`patterns.md`).
- **Design for unknowns:** consumers must tolerate unknown fields and unknown enum values (map to a fallback), or adding either becomes a breaking change.

## What counts as breaking

| Change | Breaking? |
|---|---|
| Add optional response field | Usually safe, **if** consumers ignore unknown fields |
| Add enum value | **Breaking** for consumers without a fallback (common in mobile switch statements) |
| Add required request field | Breaking |
| Remove or rename a field | Breaking |
| Change type, format, nullability, units | Breaking |
| Tighten validation | Breaking for clients that sent the now-rejected values |
| Change default, sort order, page size | Breaking by Hyrum, even if undocumented |
| Change error code/status/text | Breaking for anyone who branches on it |
| Make it slower or change rate limits | Can break timeouts and batch jobs |

## Evolving a contract
- **Prefer additive change** and keep one version (One-Version Rule): extend rather than fork. Versioned endpoints (`/v2`) are for genuine redesigns, and each live version is a maintenance cost.
- **Expand/contract** for any rename or reshape: add new alongside old, migrate consumers, measure that the old one is unused, then remove (`patterns.md`).
- **Deprecation** is compulsory or advisory. Advisory deprecations rarely finish; give a date, an owner, telemetry on remaining usage, and a migration guide.
- **Know your consumers.** Log consumer identity (client ID, app version, user agent) per call so "is anyone still using this?" has a data-backed answer.
- **Contract tests** (consumer-driven, schema diff in CI) catch breaking changes before merge. A schema diff that flags removals and type changes is the cheapest guard.

## Mobile and other long-lived clients
- Released app versions stay in use for months or years. Every backend contract change must work for the **oldest supported app version**, not just the latest.
- Maintain a supported-version policy and a **minimum version gate** (soft prompt, then forced update) the backend can raise. The gate itself must be in the very first release.
- Server-driven behaviour (remote config, feature flags, server-provided copy/layout) reduces how often a contract change needs a new binary.
- See `mobile.md`.

## Events and messages
- Events are contracts with consumers you may not know. Version the schema, keep it backwards compatible, and register it (schema registry or a shared package).
- Include an event ID (for dedupe), the entity version/sequence (for ordering), and the time it happened (not just when it was sent).
- Don't put the whole entity in every event "for convenience": it couples consumers to your internal model (Hyrum, information leakage).

## Designing the endpoints themselves

- **Resources are plural nouns, verbs only when it isn't CRUD:** `GET /orders/{id}`, `POST /orders/{id}/cancel`. One level of nesting (`/orders/{id}/items`), not four.
- **Ids are opaque strings** in the contract, even when they are integers in the database. Sequential ids leak volume and invite enumeration.
- **Collections return an envelope**, not a bare array: `{ "data": [...], "next_cursor": "…" }`. A bare array can never grow (Hyrum), and cursors keep the API from affording `offset=100000`.
- **One error envelope everywhere**: `{ "error": { "code": "order_not_found", "message": "…", "correlation_id": "…" } }`. Machine code stable, message changeable, no stack traces or SQL.
- **Status codes mean what they say:** `201` + `Location` on create, `204` on delete, `202` + a job resource for async work, `409` for conflict and idempotency replay with a different body, `429` with `Retry-After`.
- **Idempotency is a header**, not a query parameter: `Idempotency-Key` on every unsafe operation a client may retry. Store the result; replaying the same key returns the first response.
- **Filtering, sorting, paging have one convention:** `?status=paid&sort=-created_at&limit=50&cursor=…`. Whitelist sortable fields, cap `limit`, document defaults (they become contract anyway).
- **Bulk operations declare their semantics**: per-item results or all-or-nothing, and a maximum batch size. "Partially succeeded" without per-item status is a support ticket.
- **PATCH means what you documented**: merge or replace, and how to clear a field (`null` vs absence). If you can't say, use PUT with full replacement.
- **Rate limits are part of the contract**: publish the budget, return limit headers, and tell clients what to do on `429`.
- **Validate at the edge and normalise once**: trim, parse, canonicalise, then pass typed values inward.

## Webhooks (you are the consumer's producer)

- **Sign every delivery** (HMAC over body + timestamp) and document the verification recipe; unsigned webhooks are an open POST endpoint.
- **Include an event id and a sequence.** Consumers dedupe on the id and detect gaps; delivery order is not guaranteed even when you send in order.
- **Retry with exponential backoff and jitter**, for hours, with a visible attempt count. One timeout is not a client bug.
- **Assume the receiver is slow or down**: respond fast, do the work asynchronously, keep a dead-letter queue, and a replay tool for the last 7 days.
- **Treat consumer failure as your alert**, not theirs: delivery success rate is an SLI (`operability.md`).

## GraphQL and RPC specifics

- **GraphQL**: N+1 via dataloaders, query depth/cost limits, persisted queries for public APIs, `@deprecated` plus telemetry before removal, and a nullable-by-default schema that doesn't force clients to guess. Adding a non-null field to an existing type is breaking.
- **RPC (gRPC, tRPC, JSON-RPC)**: deadlines must propagate (a client timeout that leaves the server working is a duplicate-effect factory), error codes stay stable across versions, and streaming endpoints need their own backpressure story.
- In both, the rules above still hold: additive change, expand/contract, consumer telemetry, deprecation with a date.

## Misuse to avoid
- "We control all the clients" when there are mobile apps in the field, partner integrations, or scripts written by other teams.
- Versioning everything up front (`/v1` with no policy) as a substitute for compatibility discipline.
- Strict schemas on the client that crash on an unknown field.
