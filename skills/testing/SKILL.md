---
name: testing
description: Write, refactor, or review tests that prove real behavior instead of implementation details. Use when adding or changing tests in any stack, when defining a feature through tests (TDD), when reviewing tests full of mocks or "toHaveBeenCalledWith" assertions, or when deciding where test doubles belong. For Vite SPA browser tests, combine with frontend-testing.
---

# Testing

A test automates what you would otherwise check by hand. If a test would not convince you the feature works, it is not worth keeping.

## Test what you would verify manually

Ask: "How would I check this by hand?" Then automate exactly that.

- **Backend**: you would call the endpoint, read the response, and inspect the database. So the test sends real HTTP requests to the running system backed by a real (dockerized) database, then asserts on the response and the persisted state.
- **Frontend**: you would open the app, click through the flow, and look at the screen. So the test runs the whole app in a real browser, interacts as a user, and asserts on what is visible. Only network calls are stubbed. See the `frontend-testing` skill.

Prefer end-to-end. The more real pieces a test integrates, the more confidence it gives and the less it depends on internal structure.

## The anti-pattern: mirror tests

A mirror test replaces every collaborator with a double, runs the unit, and asserts which doubles were called and with what. The assertions are a second copy of the implementation.

```ts
test('createOrder charges and saves', async () => {
  const orders = { save: jest.fn() }
  const payments = { charge: jest.fn().mockResolvedValue({ id: 'ch_1' }) }

  await createOrder({ orders, payments }, { userId: 'u1', total: 30 })

  expect(payments.charge).toHaveBeenCalledWith('u1', 30)
  expect(orders.save).toHaveBeenCalledWith({ userId: 'u1', total: 30, chargeId: 'ch_1' })
})
```

It cannot fail when behavior is wrong (saving before the charge succeeds, leaving unpaid orders after a decline, still passes) and it cannot survive a harmless refactor (rename `chargeId` and it goes red). No safety, maximum friction.

Test the effects instead:

```ts
test('a declined card leaves no order behind', async () => {
  const { orders, payments } = newWorld() // real or in-memory store + fake gateway
  payments.declineNext()

  await expect(createOrder({ orders, payments }, { userId: 'u1', total: 30 }))
    .rejects.toThrow(PaymentDeclined)

  expect(await orders.findByUser('u1')).toEqual([])
})
```

"No order was left behind" is a statement about state. A mock has no state, so a mirror test cannot express it.

Read [references/mirror-tests.md](references/mirror-tests.md) when reviewing an existing suite or when unsure whether a double is justified.

## The two questions

A test earns its place only by passing both:

1. **Can it fail?** Name one realistic bug it would catch: wrong order of operations, missing rollback, off-by-one, inconsistent state. "If the line were deleted" is not an answer.
2. **Can it survive?** Rename an internal method, split the unit, swap the storage library. If behavior is identical and the test goes red, it is pinned to the code's shape, not its contract.

## Where doubles belong

Put doubles at the edge of the process, not at the edge of your modules. Their job is to remove nondeterminism, cost, or external side effects.

| Replace | Keep real |
| --- | --- |
| Network calls to third parties | Your services, repositories, utils |
| Clock, randomness, UUIDs | Domain rules and validation |
| Paid or rate-limited vendor SDKs | Serialization and mapping |
| Email, SMS, push delivery | Error handling and retries |

- For storage, prefer a real engine (dockerized or ephemeral database, temp directory) or a hand-written in-memory implementation. Both have state you can assert on.
- Never double a value, constant, enum, schema, or type. Double behavior, never data.
- A mock can simplify a genuinely complex setup. Justify it; do not reach for it first.
- Assert on a call only when the call is the observable behavior because the effect leaves the process: "a confirmation email is sent", "the gateway is charged exactly once on retry". A saved row can be read back, so never assert `repository.save` was called.

## Cover the rare cases

The happy path is rarely where bugs live. Test invalid input, empty states, duplicates, missing permissions, concurrent updates, server errors, timeouts, boundaries (0, 1, max), and unexpected orderings.

## Workflow

1. Write the test that describes the behavior as you would verify it manually.
2. Run it and watch it fail for the right reason.
3. Write the minimal code to make it pass.
4. Add the edge and error cases and make them pass.
5. Refactor freely: good tests survive refactors because they do not know about internals.
6. Run tests, typecheck, lint, and build after each change.

## Checklist

- [ ] Every test names a realistic bug it would catch
- [ ] Assertions inspect responses, returned values, stored state, visible UI, or emitted messages
- [ ] Doubles sit at the process boundary; no double for a module in this repo
- [ ] No doubled constants, enums, schemas, or types
- [ ] Call assertions only for effects that leave the process
- [ ] Edge and error cases are covered, not only the happy path
- [ ] Renaming a private method breaks no test
