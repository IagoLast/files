# Persistence, External Adapters, Coexistence, and Observability

## Repository Ports and Adapters

Isolate persistence behind abstract repository ports in `domain/<entity>.repository.ts` and implement them in `infrastructure/persistence/<tech>-<entity>.repository.ts` — regardless of whether your stack uses a typed SQL builder (Kysely, Drizzle), Prisma, TypeORM, or Mongoose/MongoDB.

### Recommended Repository Practices

- **Domain types only:** accept and return domain entities, value objects, read models, `Page<T>` / `CursorPage<T>`, `null` for absence, or `Result<T, E>` for expected business constraints. Keep database rows, ORM models, and cursor encoding inside the adapter.
- **Reject corrupt persisted states cleanly:** if a stored document or row violates an impossible domain invariant, fail loudly as an unexpected exception rather than silently fabricating defaults.
- **Not authorization-aware:** avoid passing a `Principal` into repositories. Let the calling command or query compute the authorized scope (`organizationId`, allowed IDs) and pass it down as plain data.
- **Transaction-aware `reader` and `writer`:** extend a shared `BaseRepository` reading the active transaction/session from `CommandContext`:
  - `this.reader`: joins the current command's transaction/session when present (so reads inside a command see its uncommitted writes), otherwise uses the default pool/client.
  - `this.writer`: returns the active transaction/session and throws an invariant error if called outside a command transaction.
- **Bounded reads & deterministic ordering:** bound every list/search query with an explicit limit and deterministic `ORDER BY` (with a unique tiebreaker like `id`). Apply scope filters before pagination and totals.
- **Active rows & soft deletes:** for soft-deletable entities, apply active-row filters consistently across reads and updates, and deactivate (`active = false`, `deactivatedAt = now()`) rather than hard-deleting unless hard deletion is intended.
- **Centralized audit metadata:** populate `createdAt`/`createdBy` and `updatedAt`/`updatedBy` through shared base-repository helpers (`creation()` / `modification()`) reading from `CommandContext`.
- **Translate expected constraint errors by exact name:** catch only the specific driver error code (e.g. PostgreSQL `23505` or MongoDB `E11000`) matching the exact constraint/index name and return `Result.err(...)`. Let transient transaction errors (`WriteConflict`, deadlocks) and all unexpected database errors propagate untouched.
- **Clear schema ownership:** assign schema migrations to a single owner, treat applied migrations as immutable, and prefer backward-compatible expand/contract changes.

## External Service Adapters

Adapters for third-party APIs, object storage, queues, or messaging live in `infrastructure/<system>/<system>-<capability>.ts` (or `infrastructure/providers/*.gateway.ts`) and implement `domain/<capability>.port.ts`:

- Return `null`, a discriminated union, or `Result.err(...)` for expected absence or declared remote rejections.
- Let unexpected transport errors, timeouts, and remote 5xx failures throw so they become `500 internal`.
- Configure explicit timeouts on every outgoing request.
- Keep third-party SDK types confined to `infrastructure/<system>/`.

## Coexistence with Legacy Codebases

When introducing this architecture incrementally inside an existing monolith or legacy API:
- Isolate every legacy dependency (shared collections/tables, legacy auth/session bridges, legacy outbox adapters) inside dedicated infrastructure adapters (e.g. `infrastructure/legacy/`).
- Keep new `domain/` and `application/` code completely free of legacy imports.
- When updating records shared with legacy code, preserve fields owned by the legacy system.
- For substantial endpoint reworks, move business logic into the new command/query and keep the legacy route as a thin compatibility adapter calling the same use case until deployed clients migrate.

## Observability Recommendations

Centralize tracing, structured logging, and metrics inside the `Commands`/`Queries` locators and global HTTP exception filter so use cases stay clean:

- **Traces:** emit a span per use case (`command.execute` / `query.execute`, resource = class name). Tag expected `Result.err(...)` failures on the span (e.g. `execution.outcome=err:<code>`) **without** marking the span errored; only unhandled exceptions should mark a span errored so APM error rates reflect real outages and bugs.
- **Structured JSON logs:** write one JSON object per line with trace/span correlation IDs. Log all command outcomes (`info` on ok, `warn` on expected failure), log query failures, and log unhandled exceptions once with their stack trace at the top boundary. Never log secrets or credentials.
- **Metrics:** track execution counts and duration histograms tagged by kind, name, and outcome, plus HTTP 4xx rejection counts per route, method, and problem `code` (and idempotency outcomes `executed | replayed | reused` if using keyed commands).
