# Layers, Directory Layout, Naming, and Data Modeling

These layouts and naming conventions are recommended defaults for greenfield projects. If an existing codebase already follows a consistent local variation (for example, `src/v2/modules/`, `.d.ts` domain files, `*DTO` classes, or audience subfolders under `infrastructure/api/`), prefer staying consistent with the repository rather than mixing styles.

## Recommended Directory Layout

```text
src/
├── main.ts                                          process entrypoint: logger, app, listen
├── bootstrap.ts                                     shared HTTP setup used by main.ts, e2e tests, and OpenAPI generation
├── app.module.ts                                    root Nest module importing SharedModule and feature modules
├── shared/                                          shared kernel
│   ├── domain/                                      Result, AppError & base errors, TranslatableText, Page/CursorPage
│   ├── application/                                 Command, Query, Principal types, shared ports (Clock, IdGenerator, EventOutbox)
│   ├── infrastructure/
│   │   ├── api/                                     route decorators, ApiProblem, CurrentUser/CurrentPrincipal,
│   │   │                                            auth guard, ProblemFilter, ProblemException, pagination DTOs,
│   │   │                                            validation pipe, body-limit, i18n translator & catalogs
│   │   ├── database/                                DB client setup, CommandContext, TransactionRunner, BaseRepository
│   │   ├── observability/                           execution wrapper (spans, logs, metrics), structured JSON logger
│   │   ├── commands.locator.ts                      Commands locator (CommandContext + TransactionRunner + observability)
│   │   ├── queries.locator.ts                       Queries locator (observability)
│   │   ├── system-clock.ts                          Clock port implementation using Temporal
│   │   └── config.ts                                validated environment configuration, read once at boot
│   └── shared.module.ts
└── modules/<feature>/                               kebab-case feature module (e.g. users, orders, invoices)
    ├── <feature>.module.ts                          Nest module wiring controllers, use cases, and { provide: Port, useClass: Adapter }
    ├── domain/
    │   ├── <concept>.entity.ts                      entity with identity and lifecycle: plain readonly interface
    │   ├── <concept>.value-object.ts                value without identity: plain interface or discriminated union
    │   ├── <concept>.read-model.ts                  read-optimized projection, never written back
    │   ├── <name>.error.ts                          AppError subclass shared by multiple use cases
    │   ├── <entity>.repository.ts                   abstract class: persistence port and Nest DI token
    │   └── <capability>.port.ts                     abstract class: any other driven port (or gateway) and Nest DI token
    ├── application/
    │   ├── commands/
    │   │   ├── <verb-noun>.command.ts               Command class + Args + Error union (+ single-use-case errors/patches)
    │   │   └── <verb-noun>.command.spec.ts          focused unit test
    │   └── queries/
    │       ├── <verb-noun>.query.ts                 Query class + Args + Error union (+ single-use-case errors)
    │       └── <verb-noun>.query.spec.ts            focused unit test
    └── infrastructure/
        ├── api/
        │   ├── <operation>.controller.ts            one controller per endpoint (or api/<audience>/<operation>.controller.ts)
        │   └── dto/
        │       ├── <name>.request.ts                validated request body DTO
        │       ├── <name>.parameters.ts             validated path or query parameters DTO
        │       └── <name>.response.ts               response DTO with static from(this: void, ...)
        ├── persistence/
        │   ├── <tech>-<entity>.repository.ts        concrete repository adapter (e.g. sql-user.repository.ts)
        │   └── <tech>-<entity>.repository.integration-spec.ts
        ├── outbox/                                  optional: <topic>.outbox-handler.ts
        ├── jobs/                                    optional: <task>.job.ts
        └── <system>/                                external system adapters (e.g. storage/, providers/)
            ├── <system>-<capability>.ts
            └── <system>-<capability>.integration-spec.ts
test/
├── architecture/                                    optional automated layer, naming, and boundary tests
├── e2e/                                             <resource>.e2e-spec.ts covering endpoints over real HTTP
└── support/                                         test database harness, read-only fixtures, fake HTTP servers, principal factories
```

Create only the folders and files a feature genuinely needs — avoid empty boilerplate directories.

## Default File and Symbol Naming Conventions

Using `kebab-case` filenames with explicit role suffixes makes navigation predictable and allows optional automated checks:

| Role | Default Path Pattern | Exported Symbol(s) | Example |
|---|---|---|---|
| Feature module | `modules/<feature>/<feature>.module.ts` | `export class <Feature>Module` | `users/users.module.ts` → `UsersModule` |
| Entity | `domain/<concept>.entity.ts` | `export interface <Concept>` | `user.entity.ts` → `User` |
| Value object | `domain/<concept>.value-object.ts` | `export interface` or `export type` | `money.value-object.ts` → `Money` |
| Read model | `domain/<concept>.read-model.ts` | `export interface <Concept>` | `order-summary.read-model.ts` → `OrderSummary` |
| Shared domain error | `domain/<name>.error.ts` | `export class <Name> extends AppError` | `user-not-found.error.ts` → `UserNotFound` |
| Repository port | `domain/<entity>.repository.ts` | `export abstract class <Entity>Repository` | `user.repository.ts` → `UserRepository` |
| Other driven port | `domain/<capability>.port.ts` | `export abstract class <Capability>` | `file-storage.port.ts` → `FileStorage` |
| Command | `application/commands/<verb-noun>.command.ts` | `<VerbNoun>`, `<VerbNoun>Args`, `<VerbNoun>Error` | `create-user.command.ts` → `CreateUser` |
| Query | `application/queries/<verb-noun>.query.ts` | `<VerbNoun>`, `<VerbNoun>Args`, `<VerbNoun>Error` | `get-user.query.ts` → `GetUser` |
| Controller | `infrastructure/api/<operation>.controller.ts` | `export class <Operation>Controller` | `create-user.controller.ts` → `CreateUserController` |
| Request body DTO | `infrastructure/api/dto/<name>.request.ts` | `export class <Name>Request` | `create-user.request.ts` → `CreateUserRequest` |
| Path/query params DTO | `infrastructure/api/dto/<name>.parameters.ts` | `export class <Name>Parameters` | `user.parameters.ts` → `UserParameters` |
| Response DTO | `infrastructure/api/dto/<name>.response.ts` | `export class <Name>Response` (`static from`) | `user.response.ts` → `UserResponse` |
| Repository adapter | `infrastructure/persistence/<tech>-<entity>.repository.ts` | `export class <Tech><Entity>Repository` | `sql-user.repository.ts` → `SqlUserRepository` |
| Outbox / job adapter | `infrastructure/{outbox,jobs}/<name>.{outbox-handler,job}.ts` | Handler / job class | `order-placed.outbox-handler.ts` |
| External adapter | `infrastructure/<system>/<system>-<capability>.ts` | `export class <System><Capability>` | `storage/s3-file-storage.ts` → `S3FileStorage` |

Helpful naming tips:
- **Avoid `I` prefixes on interfaces** (`User` instead of `IUser`). For DTOs, omitting the `DTO` suffix (`CreateUserRequest`) keeps names concise; keep `*RequestDTO` / `*ResponseDTO` if an existing codebase already uses it.
- **Avoid naming query-string DTOs `*.query.ts`** so they do not collide with application queries (`application/queries/*.query.ts`); use `*.parameters.ts` or `*.request.ts` instead.
- **Keep single-use-case types local:** `Args`, `Error` unions, single-use-case `AppError` classes, and patch types (`UserChanges`) belong in the command or query file rather than polluting `domain/`.
- **Value imports for Nest DI tokens:** keep constructor-injected classes (abstract ports, `Commands`, `Queries`, etc.) as value imports rather than `import type` so Nest retains runtime injection metadata.
- **Relative imports in ESM projects:** append `.js` when using `"type": "module"` + `NodeNext`.

## Layers and Dependency Direction

Aim for dependencies pointing strictly inwards: **`infrastructure → application → domain`**.

| Layer | Recommended Contents | Allowed Dependencies | Prefer Avoiding |
|---|---|---|---|
| `domain/` | Entities, value objects, read models (plain interfaces/types), abstract ports & repositories, shared `AppError`s | Own module's `domain/` and `src/shared/domain/` | Frameworks, DB drivers, Node APIs (`node:*`), `Date`, `application/`, `infrastructure/`, other modules |
| `application/` | Commands and queries, their `Args`, `Error` unions, single-use-case errors and patch types | Own module's `domain/` & `application/`, `src/shared/domain/` & `src/shared/application/`, and `@Injectable` from `@nestjs/common` | HTTP/DTO types, DB clients/ORMs, validation decorators, loggers, `Date`, `infrastructure/`, other modules |
| `infrastructure/` | Controllers, DTOs, repositories, outbox handlers, jobs, external adapters, Nest modules | Own module + `src/shared/` (keep controllers limited to `Commands`/`Queries`, use cases, DTOs, and API helpers) | Importing internals of other feature modules |

Key design recommendations:
- **Controllers go through use cases:** avoid injecting repositories, ports, or external adapters directly into controllers. Routing everything through `Commands` or `Queries` keeps authorization, transactions, and observability uniform.
- **Module isolation & cross-module reads:** prefer keeping modules independent rather than importing another module's repositories or internals. When module A needs read-only data owned by module B, define a **small read-only port owned by the consumer** (in module A's `domain/`) backed by a narrow adapter in module A's `infrastructure/`, or promote genuinely shared domain concepts to `src/shared/`.
- **Anemic domain by default:** keeping entities, value objects, and read models as plain `readonly` data and putting orchestration/rules in commands and queries keeps logic easy to trace and test.
- **Abstract classes as ports & DI tokens:** declaring ports as `abstract class` lets TypeScript check the contract while Nest uses the class itself as the injection token (`{ provide: UserRepository, useClass: SqlUserRepository }`), avoiding extra `Symbol` tokens and `@Inject(...)` boilerplate.
- **Only domain objects cross ports:** keep database rows, ORM documents, HTTP DTOs, and SDK payloads inside infrastructure adapters.
- **Inject time and ID generation:** prefer injecting a `Clock` port (returning `Temporal` values rather than mutable `Date`) and an `IdGenerator` port whenever application logic needs current time or new IDs, making tests deterministic.

## Data Modeling

These modeling habits apply across entities, value objects, read models, use-case args, and API DTOs.

### Group Related Fields Into One Object

When multiple fields describe a single sub-concept (especially fields sharing a prefix like `ownerId` and `ownerEmail`), group them into one nested type. If the concept is optional, make the whole object nullable rather than each field independently:

```ts
// Fragile: admits half-populated states (ownerId without ownerEmail)
export interface House {
  readonly ownerId: string | null;
  readonly ownerEmail: string | null;
}

// Clear: either an Owner exists with all its fields, or it is null
export interface Owner {
  readonly id: string;
  readonly email: string;
}

export interface House {
  readonly owner: Owner | null;
}
```

A standalone foreign reference to another resource (`readonly organizationId: string`) is completely fine on its own.

### Model Variants and Lifecycles as Discriminated Unions

When available fields depend on a variant or lifecycle stage, prefer a discriminated union over a literal `kind` field instead of a single interface full of optional properties:

```ts
export type SubscriptionStatus =
  | { readonly kind: 'trial'; readonly endsAt: Temporal.Instant }
  | { readonly kind: 'active'; readonly renewsAt: Temporal.Instant }
  | { readonly kind: 'canceled'; readonly canceledAt: Temporal.Instant; readonly reason: string | null };
```

Fold over closed unions with exhaustive `switch` statements ending in `assertNever(value)` so introducing a new variant surfaces every call site that needs updating at compile time.

### Prefer Literal Unions Over Booleans

Where a state may grow later, prefer `status: 'active' | 'archived'` over `isArchived: boolean`. Mark domain properties and arrays `readonly` to avoid accidental mutation.
