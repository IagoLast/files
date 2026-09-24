# Mirror Tests

A mirror test replaces every collaborator of a unit with a test double, runs the unit, and then asserts which doubles were called and with what. The assertions are a second copy of the implementation, written in a different syntax.

Such a test cannot fail when the behavior is wrong, and cannot survive a change that keeps the behavior right. Coverage metrics still rate it exactly like a real test.

A mock is a hypothesis about a collaborator. A suite built only from mocks proves your hypotheses are consistent with each other. It never proves that any of them is true.

## Smells

- **Assertions are all `toHaveBeenCalledWith`.** The observable result (return value, stored row, emitted event, error) is never inspected.
- **The arrange block is longer than the unit.** Ten doubles to exercise twenty lines means the test is reconstructing the world instead of using it.
- **Doubles for modules you own.** A double at the boundary of your own code freezes an internal decision into the suite.
- **Dead doubles.** A mock configured with a return value and never asserted exists only to stop the code from crashing. The seam is in the wrong place.
- **Mocked constants, enums, schemas, or DTOs.** See below.
- **One test per branch, mirroring the branches.** A switch with four cases and four `expect(handlerN).toHaveBeenCalled()`, but no test for the unknown case, which is the only branch with real logic.

## Worked example

Mirror test:

```ts
test('createOrder charges and saves', async () => {
  const orders = { save: jest.fn() }
  const payments = { charge: jest.fn().mockResolvedValue({ id: 'ch_1' }) }

  await createOrder({ orders, payments }, { userId: 'u1', total: 30 })

  expect(payments.charge).toHaveBeenCalledWith('u1', 30)
  expect(orders.save).toHaveBeenCalledWith({ userId: 'u1', total: 30, chargeId: 'ch_1' })
})
```

- **Can it fail?** Not on any bug that matters. Call order is unchecked, so an implementation that saves before the charge succeeds, and keeps unpaid orders after a decline, passes.
- **Can it survive?** Rename `chargeId` to `paymentRef` and it goes red although nothing observable changed.

Tested by its effects:

```ts
test('a paid order becomes visible to the customer', async () => {
  const { orders, payments } = newWorld() // in-memory store + fake gateway

  await createOrder({ orders, payments }, { userId: 'u1', total: 30 })

  expect(await orders.findByUser('u1')).toEqual([
    expect.objectContaining({ total: 30, status: 'paid' }),
  ])
})

test('a declined card leaves no order behind', async () => {
  const { orders, payments } = newWorld()
  payments.declineNext()

  await expect(createOrder({ orders, payments }, { userId: 'u1', total: 30 }))
    .rejects.toThrow(PaymentDeclined)

  expect(await orders.findByUser('u1')).toEqual([])
})
```

The second test is the one that finds production bugs, and the mirror style cannot express it.

## Where the seam belongs

Everything you own (services, repositories, domain rules, validation, mapping, error handling, retries) is the thing under test, collectively. Splitting it apart with doubles does not test the pieces more precisely; it tests seams you invented, which nobody depends on.

Replace only what sits at the edge of the process: third-party network calls, clock, randomness, UUIDs, paid or rate-limited SDKs, and email/SMS/push delivery.

For storage, prefer a real engine (ephemeral database, temp directory) or a hand-written in-memory implementation of your own interface. Both have state, so tests can assert results instead of calls.

## The mock that lies

A double is a copy, and copies drift. This turns a passing suite into misinformation.

```ts
jest.mock('./domain/status', () => ({
  OrderStatus: { PAID: 'paid' }, // the real value is 'PAYMENT_COMPLETE'
}))
```

Under test the unit writes `paid` and the assertion on `paid` stays green forever. In production it writes `PAYMENT_COMPLETE`, and the report that filters on `paid` silently returns nothing. The suite did not miss the bug; it manufactured it.

Never double a value, constant, enum, schema, or type. They are cheap to import and cost nothing to execute. Double behavior, never data.

## When call assertions are correct

Asserting on a double is right when the call is the observable behavior, because the effect leaves the system and cannot be read back:

- "A confirmation email is sent to the address on file."
- "The payment gateway is charged exactly once when the request is retried."
- "No analytics event carries the user's email address."
- "The dangerous operation is not invoked for a read-only role."

Each is a statement a product owner would recognize, about a boundary the process cannot see past. That is a contract test with a spy, not a mirror. Asserting that `repository.save` was called is none of these: the saved row can simply be read back.

## Reviewing an existing suite

1. Sort test files by the ratio of call assertions to total assertions. Start at the top.
2. For each test, answer "can it fail?" out loud. Delete every test with no answer. Deleting a mirror test loses no safety and makes the missing coverage visible instead of imaginary.
3. Rewrite the rest against effects, moving doubles out to the process edge.
4. Expect files to shrink, arrange blocks to collapse into a shared fixture, and one or two genuine bugs to surface.
