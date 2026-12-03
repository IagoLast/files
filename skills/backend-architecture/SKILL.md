---
name: backend-architecture
description: Recommended modular architecture and conventions for NestJS + TypeScript backends. Covers clean layers, file naming defaults, CQRS commands and queries, in-use-case authorization, Result error handling, RFC 9457/7807 problem responses, REST/OpenAPI contracts, transactions, concurrency, idempotency keys, transactional outbox, persistence adapters, and testing. Adapt defaults to fit an existing project's conventions.
---

# Backend Architecture (Clean NestJS + TypeScript)

A pragmatic, modular architecture guide for NestJS + TypeScript backends built around a plain domain, explicit `Command` and `Query` use cases returning `Result`, inward-pointing dependencies, and replaceable infrastructure adapters.

Treat this skill as a set of **recommended practices and sensible defaults**, not rules carved in stone. When working inside an existing codebase that already has established local conventions (folder roots, file suffixes, DTO naming, route prefixes, or test balance), inspect the project first and align with its local conventions while preserving the core architectural boundaries.

## References

Read the relevant reference inside this skill when designing, implementing, or reviewing that area:

- [layers-and-naming.md](references/layers-and-naming.md) — Recommended directory layout, default file and symbol naming conventions, layer boundaries, cross-module reads, and data modeling.
- [commands-queries-and-errors.md](references/commands-queries-and-errors.md) — Commands, queries, in-use-case authorization, multi-protocol entry points (`Commands`/`Queries`), transactions, concurrency/write skew, idempotency keys, transactional outbox, `Result`, `AppError`, RFC 9457/7807 errors, and i18n.
- [http-and-openapi.md](references/http-and-openapi.md) — REST route design, audience/visibility controller decorators, one-endpoint-per-controller pattern, DTOs, offset vs cursor pagination, streams/webhooks, exhaustive error mapping, and `oneOf` discriminators.
- [persistence-and-adapters.md](references/persistence-and-adapters.md) — Repository ports and adapters, transaction-aware `reader`/`writer`, soft deletes, bounded queries, constraint mapping, external adapters, legacy coexistence bridges, and observability.
- [testing-and-enforcement.md](references/testing-and-enforcement.md) — Pragmatic test pyramid, optional automated architecture enforcement (`dependency-cruiser`, convention specs, OpenAPI/i18n checks), toolchain recommendations, and trade-offs of rejected patterns.

## Core Architectural Recommendations

1. **Organize by feature with three layers:** prefer `src/modules/<feature>/{domain,application,infrastructure}` built on a shared kernel (`src/shared/`). Keep dependencies pointing inwards (`infrastructure → application → domain`) and avoid cross-module implementation imports.
2. **Separate commands and queries:** commands mutate state; queries only read. Prefer one use case per file, accepting a single `Args` object carrying the acting `principal` and returning `Promise<Result<Output, ConcreteErrorUnion>>`.
3. **Keep authorization inside commands and queries:** treat authorization as application business logic rather than infrastructure configuration (see [Authorization](#authorization)).
4. **Represent expected failures as values:** prefer returning `AppError` values inside `Result.err(...)` over throwing exceptions in `domain/` and `application/`. Reserve thrown exceptions for unexpected outages or bugs (HTTP `500`).
5. **Route every state change through the `Commands` locator:** whether triggered by HTTP, MCP tools, webhooks, scheduled jobs, or outbox handlers, going through the locator gives every entry point consistent transactions, observability, and error handling.
6. **Keep each command atomic and use an outbox for external effects:** wrap commands in a single transaction (commit on `ok`, roll back on `err` or exception), account for concurrency/write skew, use idempotency keys where retries could duplicate work, and emit external notifications via a transactional outbox.
7. **Make impossible states hard to represent:** group fields that belong together into objects (`owner: Owner | null`) and model variants or lifecycles as discriminated unions (`kind` in domain, OpenAPI `oneOf` + `type` on the wire).
8. **Keep controllers thin and explicit:** prefer one controller per endpoint resolving a single use case via `Commands` or `Queries`, validating inputs with DTOs, and mapping every domain error code exhaustively to an HTTP status (RFC 9457/7807 with a frozen `code` and localized `detail`).
9. **Test where each layer proves its contract:** cover HTTP contracts end-to-end, focus unit tests on application decisions and edge cases, test adapters against real databases or local stubs, and automate the architectural checks that matter most to the team.

## Authorization

**Prefer keeping authorization inside each command and query rather than in infrastructure.**

- Avoid scattering business permissions or resource-scope checks across HTTP guards, route decorators (`@Roles`), middleware, controllers, or repositories.
- Let infrastructure handle caller identification/authentication and pass a typed `Principal` into the use case's `Args`.
- Inside each command or query, place permission and resource-scope guard clauses **first** (loading only the minimal data needed to decide) and return `Result.err(new ForbiddenError())` before revealing whether a resource exists or what state it is in.
- Keep repositories authorization-agnostic: pass resolved scope (e.g. `tenantId`, `organizationId`, allowed IDs) as plain data rather than passing a `Principal`.
- Detailed authentication / identity-provider flows are intentionally left out of this skill; adapt them to your project's auth stack. See [commands-queries-and-errors.md](references/commands-queries-and-errors.md#authorization).

## Suggested Workflow

### Implementing a Feature or Endpoint

1. **Check local conventions first:** inspect `src/shared/`, a nearby feature module, DI wiring, and test helpers to align with any existing repository conventions (such as folder root, DTO suffixes, route prefixes, or pagination style).
2. **Model the domain (`domain/`):** define entities, value objects, read models, shared domain errors, and abstract repository/capability ports.
3. **Write commands and queries (`application/`):** structure each use case with authorization guard clauses first, preconditions second, and state changes/reads last. Add i18n keys for any new errors and write focused unit tests for branches, permissions, and edge cases.
4. **Add infrastructure adapters (`infrastructure/`):**
   - Implement repositories and external adapters (with integration tests where database queries, constraints, or external mappings need verification).
   - Add one controller per endpoint and its DTOs, folding `Result` with exhaustive error mapping.
   - Wire controllers, use cases, and `{ provide: Port, useClass: Adapter }` bindings in `<feature>.module.ts`.
5. **Verify contracts and behavior:** add HTTP e2e coverage for the new endpoint's success and failure cases, regenerate `openapi.json` (and any generated clients or DB types), and run lint, format check, typecheck, tests, and build.

### Reviewing Code

When reviewing rather than editing:
- Avoid modifying files unless asked.
- Point out concrete boundary or correctness issues (with file/line locations), explain the trade-off or risk, and suggest the smallest pragmatic fix.
