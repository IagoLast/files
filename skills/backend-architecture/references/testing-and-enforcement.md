# Testing, Automated Architecture Enforcement, and Trade-Offs

## Pragmatic Test Pyramid

Choose the right test level for each responsibility and avoid duplicating trivial assertions across layers:

| Target | Recommended Test | Typical Location | Focus |
|---|---|---|---|
| Controllers / HTTP endpoints | E2E over real HTTP | `test/e2e/<resource>.e2e-spec.ts` | Full contract: routes, DTO validation, auth/scope isolation, status codes, RFC 9457 `code` + translation, real persistence |
| Commands & queries | Focused unit tests (ports mocked) | Colocated: `<name>.command.spec.ts`, `<name>.query.spec.ts` | Business branches, authorization rejection before repository calls, state transitions, edge cases |
| Shared kernel & pure logic | Unit tests | Colocated: `<name>.spec.ts` | `Result`, error helpers, transactions, idempotency, pure domain rules |
| Repositories & external adapters | Integration tests (real DB / HTTP stub) | Colocated: `<adapter>.integration-spec.ts` | Complex queries, pagination/cursors, constraint-to-`Result` mapping, corrupt stored rows, grants/migrations |
| Architectural boundaries & contracts | Automated architecture specs | `test/architecture/*.spec.ts`, `src/openapi.spec.ts`, `translator.spec.ts` | Layer isolation, naming conventions, OpenAPI freshness, i18n parity |

Helpful testing guidelines:
- **Skip unit tests for controllers:** a controller's behavior is its HTTP/OpenAPI contract — test it over real HTTP instead of mocking Nest internals.
- **Avoid redundant assertions:** if an e2e test already exercises the happy path through a real database, use unit tests to cover fast combinatorial branches, permission denials prior to DB access, and edge cases that are awkward or slow to set up over HTTP.
- **Use real migrations and the runtime DB role:** run integration and e2e tests against a database built from real migrations (e.g. Testcontainers) using the app's actual runtime privileges so schema drift or missing grants surface early.
- **Keep shared fixtures read-only:** tests that mutate data should create their own records so specs remain independent.
- **Write specs as readable sentences:** e.g. `should return user_not_found when the user does not exist`.

## Optional Automated Architecture Enforcement

Automating the conventions your team cares about removes friction from code review. Adopt the checks that match your repository:

| Check | Suggested Implementation |
|---|---|
| Layer direction (`infrastructure → application → domain`), module isolation, controllers only through `Commands`/`Queries`, no test/dev imports in `src/`, no cycles | `dependency-cruiser` run inside `test/architecture/layers.spec.ts` |
| Domain file suffixes & class rules | `test/architecture/domain.spec.ts` |
| One use case per file, matching `Args` export, zero `throw`/`try`/`catch` in module `domain/` or `application/` | `test/architecture/use-cases.spec.ts` |
| One controller per file, one route handler, single `Commands`/`Queries` dependency, present in `openapi.json` and covered by e2e | `test/architecture/controllers.spec.ts` |
| No framework/driver/Node imports in `domain/`; only `@Injectable` in `application/`; no `Date` outside `infrastructure/` | Linter `no-restricted-imports` and `no-restricted-globals` overrides |
| Exhaustive error status mapping, exhaustive switches, no forgotten `await` | TypeScript (`satisfies Record<...>`, `assertNever`), `switch-exhaustiveness-check`, `no-floating-promises`, `no-misused-promises` |
| `openapi.json` freshness, baseline problem codes (`400`/`401`/`403`/`413`), `oneOf` `type` discriminators + mappings | `src/openapi.spec.ts` |
| Translation key completeness and `{placeholder}` parity across locales | Typed catalogs + `translator.spec.ts` |
| Aligned Node versions across `.nvmrc`, `package.json`, and `Dockerfile`; pinned dependency versions | `test/architecture/toolchain.spec.ts` |

## Toolchain Recommendations

- **Strict TypeScript:** enable `strict`, `exactOptionalPropertyTypes`, `noUncheckedIndexedAccess`, and `verbatimModuleSyntax`.
- **Native ESM (`"type": "module"`, `NodeNext`)** on greenfield services; keep CJS/bundler imports intact on existing projects unless migrating intentionally.
- **Fast type-aware lint & formatting:** tools like `oxlint` (or typed ESLint) + `oxfmt`/Prettier; keep `consistent-type-imports` off if using Nest's `emitDecoratorMetadata` so injected class tokens stay value imports.
- **Generated contracts as build artifacts:** commit generated `openapi.json` (and generated API clients or DB types), mark them `linguist-generated` in `.gitattributes`, never edit them by hand, and gate freshness in CI.
- **Minimal, high-signal comments:** avoid narrating what code already expresses; reserve comments for non-obvious invariants, `why` decisions, `Result.getOrThrow()` justifications, and `static readonly transaction = 'none'` explanations.

## Common Trade-Offs (Patterns Typically Avoided)

Understanding *why* these patterns are avoided makes it easier to decide if an exception is ever warranted:

- **Authorization in guards, route decorators, controllers, or repositories:** couples permissions to HTTP transport and risks inconsistent enforcement across jobs, webhooks, MCP tools, or composed commands.
- **Global URI versioning (`enableVersioning`):** struggles with mixed prefixes like `/public/v1/...`; explicit controller decorators keep route construction transparent.
- **Global interceptor unwrapping `Result`s:** hides per-endpoint error-to-HTTP-status mapping, making contract reviews harder.
- **Throwing `HttpException` or domain errors from use cases:** removes failure modes from TypeScript signatures, encourages defensive `catch` blocks, and mixes business rejections into APM error rates.
- **Sending emails, webhooks, or messages directly inside or right after a transaction:** cannot roll back on failure and drops messages on crash; a transactional outbox solves both atomically.
- **Bags of optional fields or parallel nullable properties:** pushes invariants into runtime guesses instead of compile-time types.
- **Context headers (`X-Tenant-ID`, `X-Organization-ID`):** hurts URL cacheability, OpenAPI clarity, and explicit resource authorization.
- **Ambient `Date` in domain or application logic:** blurs instants vs calendar dates and ties behavior to server time zones; `Temporal` + `Clock` avoids both.
- **Unit testing controllers:** duplicates thin wiring checks while missing validation pipes, serialization, HTTP statuses, and exception filters.
