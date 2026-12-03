# Commands, Queries, Authorization, Transactions, and Errors

## Commands and Queries

Place application business logic in explicit commands and queries under `src/modules/<feature>/application/`.

- **Commands** (`application/commands/<verb-noun>.command.ts`): change state; named as imperative verbs (`CreateUser`, `UpdateUser`, `DeleteUser`, `ApproveLeaveRequest`).
- **Queries** (`application/queries/<verb-noun>.query.ts`): read-only, never mutate state; named as read operations (`GetUser`, `ListUsers`, `SearchOrders`).

### Recommended Contracts

```ts
// src/shared/application/command.ts
export interface CommandArgs<P extends Principal = Principal> {
  readonly principal: P;
}
export interface Command<Args extends CommandArgs, Output, Err = BaseError> {
  execute(args: Args): Promise<Result<Output, Err>>;
}

// src/shared/application/query.ts
export interface QueryArgs<P extends Principal = Principal> {
  readonly principal: P;
}
export interface Query<Args extends QueryArgs, Output, Err = BaseError> {
  execute(args: Args): Promise<Result<Output, Err>>;
}
```

### Guard-Clause Structure (Top to Bottom)

Structure every command and query to read linearly from top to bottom with early `return Result.err(...)` guard clauses (avoiding deep nesting and `else` after `return`):

1. **Authorization first:** check that `principal` may perform the action and that the target resource falls within their scope. Load **only** the minimal data required for that decision first. Return `Result.err(new ForbiddenError())` immediately on denial so unauthorized callers learn nothing about whether the resource exists or its state.
2. **Preconditions & business rules:** check existence (`NotFound`), valid lifecycle state, uniqueness/conflicts, and domain invariants — each as an early `return Result.err(...)`.
3. **Work & return:** perform the read or state mutations (plus outbox events if needed) and `return Result.ok(...)`.

### Command Example

```ts
import { Injectable } from '@nestjs/common';
import type { Command, CommandArgs } from '../../../../shared/application/command.js';
import type { UserPrincipal } from '../../../../shared/application/principal.js';
import { ForbiddenError } from '../../../../shared/domain/errors.js';
import { Result } from '../../../../shared/domain/result.js';
import { UserNotFound } from '../../domain/user-not-found.error.js';
import { UserRepository } from '../../domain/user.repository.js';

export interface UserChanges {
  readonly name?: string;
}

export interface UpdateUserArgs extends CommandArgs<UserPrincipal> {
  readonly userId: string;
  readonly changes: UserChanges;
}

export type UpdateUserError = ForbiddenError | UserNotFound;

@Injectable()
export class UpdateUser implements Command<UpdateUserArgs, void, UpdateUserError> {
  constructor(private readonly users: UserRepository) {}

  async execute({ principal, userId, changes }: UpdateUserArgs): Promise<Result<void, UpdateUserError>> {
    if (!this.canUpdateUser(principal, userId)) {
      return Result.err(new ForbiddenError());
    }
    const user = await this.users.find(userId);
    if (user === null) {
      return Result.err(new UserNotFound());
    }
    if (changes.name !== undefined && changes.name !== user.name) {
      await this.users.rename(user.id, changes.name);
    }
    return Result.ok();
  }

  private canUpdateUser(principal: UserPrincipal, userId: string): boolean {
    return principal.userId === userId || principal.permissions.has('users.update');
  }
}
```

### Query Example

```ts
import { Injectable } from '@nestjs/common';
import type { UserPrincipal } from '../../../../shared/application/principal.js';
import type { Query, QueryArgs } from '../../../../shared/application/query.js';
import { ForbiddenError } from '../../../../shared/domain/errors.js';
import type { Page, PageRequest } from '../../../../shared/domain/page.js';
import { Result } from '../../../../shared/domain/result.js';
import type { User } from '../../domain/user.entity.js';
import { UserRepository } from '../../domain/user.repository.js';

export interface ListUsersArgs extends QueryArgs<UserPrincipal> {
  readonly page: PageRequest;
}

export type ListUsersError = ForbiddenError;

@Injectable()
export class ListUsers implements Query<ListUsersArgs, Page<User>, ListUsersError> {
  constructor(private readonly users: UserRepository) {}

  async execute({ principal, page }: ListUsersArgs): Promise<Result<Page<User>, ListUsersError>> {
    if (!principal.permissions.has('users.read')) {
      return Result.err(new ForbiddenError());
    }
    return Result.ok(await this.users.list({ organizationId: principal.organizationId, page }));
  }
}
```

### Practical Use-Case Guidelines

- **Single `Args` object with the narrowest eligible `Principal`:** typing `CommandArgs<UserPrincipal>` (or `AnonymousPrincipal`, `SystemPrincipal`, etc.) prevents invalid callers at compile time.
- **Concrete error union:** export `<UseCase>Error = ErrorA | ErrorB` rather than the abstract `AppError` so callers can handle every failure exhaustively.
- **Favor natural idempotency:** when the requested end state already holds (deleting something already absent, transitioning to the current state, or applying an empty/no-op `PATCH`), prefer returning `Result.ok()` without writing instead of returning noisy conflict errors. Parent-resource scoping and permission checks still fail as usual.
- **Composition:** when one command needs another command, inject the inner command directly in the constructor and call `execute(...)` — never inject the `Commands` locator into business code. Direct injection shares the caller's transaction and avoids duplicate observability spans.

## Authorization

**Prefer placing all authorization logic inside commands and queries rather than in infrastructure.**

- Avoid encoding business permissions or resource-scope rules in HTTP guards, route decorators (`@Roles`), middleware, controllers, or repositories.
- **Why this pays off:**
  - Every entry point (HTTP controllers, MCP tools, webhooks, scheduled jobs, outbox handlers, composed commands) automatically enforces the same rules.
  - Permission checks are fast and easy to unit-test alongside business rules without booting HTTP or a database.
  - Repositories stay simple, reusable data-access adapters.
- **Recommended boundary:**
  - Infrastructure authenticates the caller and constructs a typed `Principal` passed into `Args`.
  - The **command or query** evaluates permissions and target resource scope in its **first guard clauses**, returning `Result.err(new ForbiddenError())` on denial.
  - Derive tenant/organization scope from the `Principal` (not from caller-supplied query/body parameters), except for explicit cross-tenant admin operations that verify elevated permissions.
  - **Repositories never take a `Principal`:** the use case resolves the authorized scope (e.g. `organizationId`, allowed IDs) and passes it down as plain data.
  - **Controller presentation:** keep the use case truthful (`ForbiddenError`). If an endpoint prefers hiding resource existence behind `404` instead of `403`, map that explicitly in the controller.

## Locators, Entry Points, Transactions, and Concurrency

### Every Entry Point Goes Through `Commands` and `Queries`

Entry points resolve their use case once (typically in the constructor, so missing providers fail at boot) via the `Commands` or `Queries` locator:

- **HTTP controllers:** pass the request's authenticated or anonymous `Principal`.
- **MCP tools / GraphQL / RPC handlers:** map tool/RPC inputs into `Args`, execute through the locator, and fold the `Result`.
- **Webhooks:** verify signatures and raw payloads at the edge, then invoke a command as `SystemPrincipal` so webhook retries benefit from transactions and idempotency.
- **Scheduled jobs / crons and outbox handlers:** invoke commands via `Commands` as `SystemPrincipal` so background mutations get the same transactions, logging, and metrics as user requests.

Rule of thumb: if something mutates domain state without going through a command, treat it as a smell regardless of which protocol triggered it.

### Transactions

- **Transactional by default:** `Commands.get(MyCommand)` wraps execution in:
  1. `CommandContext.run(args.principal, ...)` (`AsyncLocalStorage` holding `principal` and the active transaction/session).
  2. Observability wrapper (trace span, structured logs, metrics).
  3. `TransactionRunner.run(...)` (opens one database transaction).
- **Commit / rollback:** returning `Result.ok(...)` commits; returning `Result.err(...)` or throwing an exception rolls back.
- **Implicit transaction propagation:** repositories pick up the active transaction from `CommandContext` (`this.reader` / `this.writer`), keeping transaction handles out of domain ports.
- **Await all async work:** detached or unawaited promises escape the transaction context (enforce `no-floating-promises` in lint).
- **Narrow opt-out (`static readonly transaction = 'none'`):** use only for entry-point commands that make zero database writes and whose core effect is an external call a DB transaction cannot roll back; include a short comment explaining why.

### Concurrency: What Transactions Do and Do Not Protect

Most production databases under default isolation (such as PostgreSQL Read Committed / Repeatable Read or MongoDB snapshot isolation) do **not** provide full serializability:

- **Write-write conflicts on the same record** are handled well by row locks or optimistic retry (`WriteConflict`), re-evaluating guard clauses against fresh state when the runner retries.
- **Write skew is not prevented automatically:** a guard clause that *reads* a set of rows and *writes* a different row (e.g. "count active members < plan limit → insert member") can race under concurrent requests.
- **Recommended patterns, in order of preference:**
  1. **Unique index / constraint:** encode uniqueness invariants in the database ("one active subscription per user", "unique name per organization") and translate that specific constraint violation into a domain `Result.err(...)` inside the repository adapter.
  2. **Common written anchor:** for cross-record invariants like plan quotas, update a shared anchor record inside the transaction (e.g. increment a counter or version field on the parent organization) so concurrent commands genuinely conflict and serialize/retry.
  3. **Conditional writes:** fold preconditions into the update filter (`WHERE id = $1 AND status = 'pending'`) and treat zero matched rows as the domain error — ideal for state-machine transitions.
- **Never swallow transient transaction/conflict errors in adapters:** let the transaction runner retry them transparently; only translate declared constraint errors by constraint/index name.

### Idempotency Keys (For Operations That Cannot Be Naturally Idempotent)

Natural idempotency (`DELETE`, `PATCH`, client-generated UUIDs) makes most retries safe. For commands where a retry would genuinely duplicate work — such as server-generated IDs or enqueuing a customer-facing message — consider opt-in **keyed idempotency** via the `Idempotency-Key` HTTP header:

- Mark the command explicitly (e.g. `static readonly idempotency = 'keyed' as const`) so `Commands.get(...)` returns a typed `KeyedCommand` whose `execute(args, { idempotencyKey })` adds `IdempotencyKeyReused` to the error union at compile time.
- Keep the key as an execution option read by the locator, not a business argument inside the command.
- Scope stored records by `<principal.kind>:<principal.userId>` + key + canonical payload fingerprint (e.g. SHA-256 of command name and args), all written inside the command's transaction:
  - Same key + same fingerprint → replay stored output without re-executing.
  - Same key + different fingerprint → return `IdempotencyKeyReused` (typically HTTP `422`).
  - Failed `Result` → rolls back the reservation so the key stays usable.

### Transactional Outbox

When a command needs to trigger external side effects (emails, push notifications, webhooks, cross-service events):
- Avoid calling external notification systems inside a DB transaction (cannot roll back) or in memory right after commit (lost if the process crashes).
- Insert an event row through a shared `EventOutbox` port inside the command's transaction so state and event commit or roll back atomically.
- Run a background dispatcher that claims due rows with a lease (safe across replicas), delivers at-least-once with retry/backoff, and retains permanently failed rows with their last error. Nudging the dispatcher after commit keeps latency low.
- Make handlers idempotent: state-changing handlers invoke a command via `Commands` as `SystemPrincipal`; pure notification handlers call their external adapter directly.
- Name event `type`s in the past tense (`order_placed`), freeze them once shipped, and store structured facts/IDs rather than translated text.

## Error Handling, `Result`, and Translations (RFC 9457 / 7807)

### Values for Expected Failures, Exceptions Only for Outages/Bugs

- **Avoid `throw`, `try`, and `catch` in module `domain/` and `application/`:** model every expected failure as an `AppError` subclass returned in `Result.err(...)`.
- **Shared base errors:** `UnauthorizedError` (`'unauthorized'`), `ForbiddenError` (`'forbidden'`), `NotFoundError` (`'not_found'`), `ValidationError` (`'validation'`), `ConflictError` (`'conflict'`).
- **Specific errors:** declare a frozen literal `readonly code = '<snake_case>'` and pass a `TranslatableText`:

```ts
import { AppError } from '../../../shared/domain/errors.js';
import { text } from '../../../shared/domain/text.js';

export class UserNotFound extends AppError {
  readonly code = 'user_not_found';

  constructor() {
    super(text('errors.users.notFound', 'There is no such user'));
  }
}
```

- **Placement:** keep single-use-case errors in that use case's file; place errors returned by several use cases in `domain/<name>.error.ts`.
- **Port return types:** use `T | null` for normal absence, a discriminated union for multi-state lookups, or `Result<T, E>` for expected constraint errors.
- **`Result.getOrThrow()`:** use only when failure is provably impossible at that call site, accompanied by a comment explaining why.
- **Exceptions:** reserve for unhandleable failures (database down, timeouts, invariant bugs, invalid config). Let them propagate untouched so transactions roll back, trace spans mark errored, stacks log once, and the global filter returns HTTP `500 internal`.
- **Where `try`/`catch` makes sense in infrastructure:** (1) mapping an expected driver/SDK error into `null` or `Result.err(...)` while rethrowing everything else, or (2) observing/rolling back and rethrowing.
- **`ProblemException`:** throw only at the HTTP edge (controller fold or global guard/pipe) so the global exception filter serializes the problem document.

### RFC 9457 / 7807 Problem Documents & i18n

Return non-2xx errors as `application/problem+json` with `Content-Language` (`401` also sends `WWW-Authenticate: Bearer`):

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "code": "user_not_found",
  "detail": "There is no such user"
}
```

- **`code` is the wire contract:** keep shipped codes frozen; clients branch on `code`, never on `status` or localized `detail`.
- **Recommended HTTP status taxonomy:**
  - `400 validation` — DTO/path/query contract violation (includes field `errors`; reserve `400` for caller contract bugs, not domain rules).
  - `401 unauthorized` — missing, invalid, or expired credentials.
  - `403 forbidden` — caller lacks permission or scope.
  - `404 not_found` / `<entity>_not_found` — resource does not exist.
  - `409 conflict` — uniqueness or state conflict.
  - `413 payload_too_large` — body exceeds configured limit.
  - `422` — domain/business rule rejection that does not fit `403`/`404`/`409`.
  - `500 internal` — opaque error for unhandled exceptions.
- **Translations:** keep domain and application code free of user-facing literals by carrying `TranslatableText` (`key`, English `fallback` for logs, optional `params`). Type locale catalogs against the primary catalog so missing translations fail at compile time, and test placeholder parity across locales.
