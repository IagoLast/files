# HTTP Layer, Controllers, DTOs, Pagination, and OpenAPI

## Routes and Controller Decorators

Prefer custom route/audience decorators over raw `@Controller()` so route prefixes, authentication visibility, and baseline OpenAPI error responses stay consistent and fail-closed:

```ts
// Version-prefixed default:
@ApiController({ version: 1, path: 'users' })              // /v1/users (authenticated)
@ApiController({ version: 1, path: 'users/:userId' })      // /v1/users/:userId (authenticated)
@PublicApiController({ version: 1, path: 'health' })       // /public/v1/health (anonymous)

// Alternative audience-prefixed style (useful when multiple distinct consumer apps share one API):
// @V2Controller('admin/users') or @V2Controller('public/health')
```

### REST Route Recommendations

- **English, resource-oriented paths:** plural `kebab-case` nouns, `:camelCase` path parameters, `camelCase` query parameters; avoid trailing slashes.
- **Standard status codes:**
  - `GET` → `200 OK`
  - `POST` (create on collection) → `201 Created` (return the created resource or at least its id)
  - `PATCH` (partial update: omitted fields stay untouched, empty patch succeeds as a no-op) → `204 No Content`
  - `PUT` (replace or client-ID upsert) → `204 No Content`
  - `DELETE` (idempotent) → `204 No Content`
- **State transitions & cloning:**
  - Simple state write → `PATCH` (`{ "status": "archived" }`).
  - Transition with its own data → noun sub-resource (`POST /v1/orders/:orderId/cancellations`).
  - Duplicating/cloning a resource → creation with `sourceId` (`POST /v1/templates { sourceId }`) before resorting to a verb route.
- **Shallow nesting:** nest at most one level, only when the child cannot exist without its parent.
- **`/v1/me`:** convenient resource for the signed-in caller's own data.
- **Avoid context headers (`X-Organization-ID`):** pass target resources explicitly in the URL or derive tenant scope from the authenticated `Principal`.
- **Per-endpoint versioning:** keep the existing version for additive changes; for breaking changes, add `<operation>-v<next>.controller.ts` beside the old controller (optionally reusing the same use case) until deployed clients migrate.

## One Endpoint, One Controller

Prefer one controller class per endpoint (`infrastructure/api/<operation>.controller.ts`). A controller has three focused responsibilities: map HTTP inputs into `Args`, execute its single resolved use case, and fold the `Result`.

```ts
import { Body, HttpCode, HttpStatus, Param, Patch } from '@nestjs/common';
import { ApiNoContentResponse, ApiOperation } from '@nestjs/swagger';
import type { Command } from '../../../../shared/application/command.js';
import type { UserPrincipal } from '../../../../shared/application/principal.js';
import { ApiController } from '../../../../shared/infrastructure/api/api-controller.decorator.js';
import { ApiProblem } from '../../../../shared/infrastructure/api/api-problem.decorator.js';
import { CurrentUser } from '../../../../shared/infrastructure/api/current-principal.decorator.js';
import { ProblemException } from '../../../../shared/infrastructure/api/problem.js';
import { Commands } from '../../../../shared/infrastructure/commands.locator.js';
import {
  UpdateUser,
  type UpdateUserArgs,
  type UpdateUserError,
} from '../../application/commands/update-user.command.js';
import { UpdateUserRequest } from './dto/update-user.request.js';
import { UserParameters } from './dto/user.parameters.js';

const STATUS_BY_CODE = {
  forbidden: HttpStatus.FORBIDDEN,
  user_not_found: HttpStatus.NOT_FOUND,
} as const satisfies Record<UpdateUserError['code'], HttpStatus>;

@ApiController({ version: 1, path: 'users/:userId' })
export class UpdateUserController {
  private readonly updateUser: Command<UpdateUserArgs, void, UpdateUserError>;

  constructor(commands: Commands) {
    this.updateUser = commands.get(UpdateUser);
  }

  @Patch()
  @HttpCode(HttpStatus.NO_CONTENT)
  @ApiOperation({ summary: 'Update fields of a user; omitted fields remain unchanged' })
  @ApiNoContentResponse()
  @ApiProblem(404, 'There is no such user', 'user_not_found')
  async patch(
    @CurrentUser() principal: UserPrincipal,
    @Param() parameters: UserParameters,
    @Body() request: UpdateUserRequest,
  ): Promise<void> {
    const changes = request.name === undefined ? {} : { name: request.name };
    const result = await this.updateUser.execute({ principal, userId: parameters.userId, changes });
    result.fold((value) => value, this.handleError);
  }

  private handleError(this: void, error: UpdateUserError): never {
    throw new ProblemException(STATUS_BY_CODE[error.code], error);
  }
}
```

### Exhaustive Error Mapping Options

Either of these compiler-checked patterns works well — avoid a catch-all `default` that silently maps unknown errors:

- **Status lookup table (`satisfies Record<Error['code'], HttpStatus>`):** great when every branch simply maps `code → status`.
- **Exhaustive `switch (error.code)` with `default: return assertNever(error)`:** great when a branch needs custom presentation (such as turning `forbidden` into `404` to hide resource existence) or delegates shared base errors to a helper like `problemFor(error)`. For single-member error types where a `switch` cannot narrow `default` to `never`, throw `problemFor(error)` directly.
- Annotate `handleError` (and `handleSuccess` / `static from`) with `this: void` when they do not use `this`, so passing them directly to `result.fold(...)` passes `unbound-method` checks.
- Document endpoint errors with `@ApiProblem(status, description, ...codes)`. Remember that in Nest/Swagger a method-level decorator for an HTTP status replaces a class-level one for the same status, so re-list inherited baseline codes if overriding `400`, `401`, `403`, or `413`.

## DTOs (`infrastructure/api/dto/`)

- **One class per file:** `<name>.request.ts` (body), `<name>.parameters.ts` (path/query params — avoid `.query.ts`), `<name>.response.ts` (response). (Keep `*DTO` suffixes if your codebase already uses them.)
- **Strict validation:** configure the global `ValidationPipe` with `whitelist: true` and `forbidNonWhitelisted: true` so unexpected fields fail with `400 validation` rather than being silently stripped. Validate path IDs (`@IsUUID()`, `@IsInt()`) so malformed IDs return `400` instead of `404`.
- **Body limits:** cap JSON request bodies (e.g. `100kb`, answering `413 payload_too_large`). For large binary uploads, prefer handing out short-lived signed upload URLs/forms directly to object storage.
- **Document every property** with `@ApiProperty({ description, ... })` or `@ApiPropertyOptional(...)` so `openapi.json` stays self-describing.
- **Explicit response mapping:** expose `static from(this: void, domainValue): XResponse` on response DTOs rather than returning domain objects or DB rows directly.

## Pagination: Choose Offset or Cursor Explicitly

Model offset and cursor pagination as **two distinct contracts** rather than mixing them into one type:

- **Offset pagination** (`page` + `pageSize`, or `limit` + `offset`, returning `{ items, total, ... }`): best for finite, jumpable tables and backoffice lists. If using page numbers, prefer **1-based** `page` to avoid off-by-one ambiguity. Apply defaults (e.g. `limit = 20`, max `100`) in the controller so queries always receive concrete numbers.
- **Cursor pagination** (`cursor` + `limit`, returning `{ items, nextCursor: string | null }`, no `total`): best for feeds, chat history, and infinite scroll — stable under concurrent inserts and avoids `COUNT(*)`. Treat `cursor` as an **opaque string** encoded/decoded inside the repository adapter, always backed by a deterministic sort order with a unique tiebreaker (e.g. `id`).

## Variants in the API (`oneOf` + `type` Discriminator)

Expose polymorphic shapes as one DTO class per variant with a frozen literal `type` discriminator:

```ts
@ApiExtraModels(CardPaymentResponse, BankTransferPaymentResponse)
export class OrderResponse {
  @ApiProperty({
    description: 'Payment method used for the order',
    oneOf: [
      { $ref: getSchemaPath(CardPaymentResponse) },
      { $ref: getSchemaPath(BankTransferPaymentResponse) },
    ],
    discriminator: {
      propertyName: 'type',
      mapping: {
        card: getSchemaPath(CardPaymentResponse),
        bank_transfer: getSchemaPath(BankTransferPaymentResponse),
      },
    },
  })
  paymentMethod!: CardPaymentResponse | BankTransferPaymentResponse;
}
```

- Declare each variant's literal `type` (`@ApiProperty({ enum: ['card'] }) type!: 'card'`) and only the fields that belong to that variant.
- For polymorphic requests, validate each variant via `@ValidateNested()` + `@Type(() => Base, { discriminator: { property: 'type', subTypes: [...] }, keepDiscriminatorProperty: true })`.
- Map domain `kind` ↔ wire `type` exhaustively inside `from()`.

## Streams, Files, and Signed Webhooks

- **Files & streams:** return `StreamableFile` (or shared response helpers when `@Res()` is unavoidable) and keep stream/header details strictly inside the controller.
- **Signed webhooks:** treat raw-body webhooks as an explicit HTTP-edge concern — preserve raw bytes for signature verification, verify signature and sender before parsing or dispatching, exclude webhook routes from client OpenAPI specs, and map the verified event to an idempotent command run as `SystemPrincipal`.
