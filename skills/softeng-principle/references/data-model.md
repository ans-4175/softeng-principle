# Data model, queries and migrations

Most "why is it slow" and "why are there two of them" questions end here. Application code is easy to regenerate; data outlives it. Treat the schema as the contract, not as scaffolding the ORM owns.

## Start from the invariants

Before tables and columns, write the sentences that must never be false:

- "A booking belongs to exactly one user and one venue."
- "A user is charged once per booking, no matter how many times we retry."
- "An invoice total equals the sum of its lines."
- "An email is unique per account."

Each invariant should end up enforced by the database, not by a code path that one future change will forget (Saltzer–Schroeder: complete mediation; Gall: simplest thing that actually holds).

## Schema rules

| Rule | Why |
|---|---|
| `NOT NULL` by default, nullable only when "unknown" is a real state | Every nullable column is a branch every query has to remember |
| **Unique constraints** on natural keys (email per tenant, slug, external id) | Duplicates come from races, and only the database can stop a race |
| **Foreign keys** with explicit `ON DELETE` behaviour | Orphan rows become bugs nobody can see |
| **Check constraints** for ranges and enums (`status IN (…)`, `amount >= 0`) | Makes invalid states unrepresentable |
| **Money as integer minor units** (or `numeric`), never `float` | `0.1 + 0.2 ≠ 0.3` is a refund dispute |
| **Timestamps in UTC** (`timestamptz`), render in local time | "It was booked yesterday" in another timezone |
| **IDs**: sequential for internal ordering, UUID for public exposure | Sequential ids leak volume and invite enumeration |
| `created_at`, `updated_at`, and `deleted_at` where soft delete is used | Debugging without timestamps is archaeology |
| No business rule that exists only in application code when a constraint can express it | Two writers, one rule, zero enforcement |

## Indexes

- Every foreign key gets an index (Postgres does not create one). Missing FK index is the most common cause of a slow delete and a slow join.
- Index the columns you filter and sort on, in the order the query uses them: `(tenant_id, created_at DESC)` serves "my recent items", `(created_at)` alone does not.
- Composite index order matters: leftmost prefix usable. A leading low-cardinality column alone is mostly useless.
- Partial indexes for the hot subset: `WHERE deleted_at IS NULL`, `WHERE status = 'pending'`.
- Covering indexes (`INCLUDE`) for read-heavy list queries.
- Every index costs write throughput and disk. Unused indexes are a tax; check usage before adding more.
- Text search, case-insensitive lookups and JSON filters need the right index type (`GIN`, expression index, `citext`) — otherwise they scan.

## Queries

| Shape | Problem | Fix |
|---|---|---|
| List endpoint with no `LIMIT` | Grows with the data until it falls over | Default and maximum page size |
| Fetch all rows, filter in code | Transfers the table, then sorts a list in memory | Filter and sort in the query |
| `SELECT *` | Pulls blobs and columns nobody reads; breaks on schema change | Select the columns used |
| N+1 | One query per row inside a loop or render | Join, `IN`, or a batched dataloader |
| `OFFSET 10000` | Scans everything before the offset; rows shift between pages | Keyset (cursor) pagination |
| `COUNT(*)` on every list page | Full scan for a number nobody reads | Approximate counts, or drop the total |
| OR across different columns | Often defeats indexes | Union of indexed queries, or a search index |

Measure before optimising: run `EXPLAIN (ANALYZE, BUFFERS)` and look for sequential scans on big tables, row estimates far off reality, and nested loops with high counts. A missing index and a wrong query shape look identical from the browser.

## Transactions and concurrency

- One transaction per logical unit of work; if two writes must both happen, they belong together (money, inventory, membership).
- Read-modify-write without a guard loses updates: use `UPDATE … WHERE version = ?`, `SELECT … FOR UPDATE`, or an atomic increment.
- Keep transactions short. Never call a remote API while holding a lock; the queue waits with it.
- Unique constraint violations are a normal outcome of concurrency: catch them and decide (retry, return 409), don't pre-check then insert.
- Default isolation is not enough for invariants that span rows. If you cannot reason about the level you are on, use a constraint or a lock instead of hoping.

## Migrations

Follow the expand → migrate → switch → contract sequence in `patterns.md`, plus the operational rules:

- Every migration must be safe while the **old and new code both run** — that is the actual deploy state.
- Adding a column with a default rewrites the table on older engines; add nullable, backfill in batches, then set the default.
- Create indexes concurrently on large tables; run backfills in chunks with a checkpoint and a progress metric.
- Destructive steps (drop column/table, delete rows, rename) are one-way doors: backup verified, separate change, human approval.
- A migration that cannot be re-run is a migration that will be interrupted halfway. Make it idempotent.

## Deletion and retention

- Soft delete is a filter, not a delete: every query must exclude deleted rows. Forgetting once produces "ghost" data in a list.
- Uniqueness with soft delete needs a partial unique index (`WHERE deleted_at IS NULL`), otherwise the deleted row blocks the new one.
- Hard delete needs the cascade decision written down: what dies with the parent, what is orphaned, what must be archived.
- Retention is a schedule, not an intention: who deletes old rows, when, and how it is verified.
- Personal data deletion must reach backups, caches and derived tables, or it will come back.

## Multi-tenancy

- `tenant_id` on every row that belongs to a tenant, in every unique constraint and every index.
- Filtering by tenant belongs in one place (middleware, repository, row-level security), not repeated in 40 handlers where one will forget.
- Never trust a tenant id from the request; resolve it from the authenticated session.

## Misuse to avoid

- Indexing every column "for speed" — writes slow down, the planner ignores most of them.
- A JSON column instead of a table, so nothing can be constrained, joined or indexed properly.
- Storing money, dates or coordinates as strings because the ORM was easier.
- Deriving critical state (balance, stock, status) only by summing other tables on every read, with no invariant to protect it.
- Adding a column per feature until the table is 60 columns and every query selects `*`.
- Treating the ORM's model as the schema: no reviewer ever sees the actual constraints.
