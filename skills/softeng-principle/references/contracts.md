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

## Misuse to avoid
- "We control all the clients" when there are mobile apps in the field, partner integrations, or scripts written by other teams.
- Versioning everything up front (`/v1` with no policy) as a substitute for compatibility discipline.
- Strict schemas on the client that crash on an unknown field.
