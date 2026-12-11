# Chapter 020: Transactions and Sessions

## Learning goals

Understand when a transaction helps, start a session, run related operations atomically, and avoid unsafe transaction patterns.

## 1. Why transactions exist

A transaction groups multiple database operations so that they commit together or roll back together. Use one when a business action must update multiple documents/collections consistently, such as moving funds between two accounts. Prefer a data model that can use one atomic document update when that is sufficient; transactions add coordination cost.

Transactions require a MongoDB deployment that supports them, such as a replica set or sharded cluster. A standalone local server may not support multi-document transactions.

## 2. Mongoose transaction helper

```js
await mongoose.connection.transaction(async (session) => {
  await Account.updateOne(
    { _id: sourceId, balance: { $gte: amount } },
    { $inc: { balance: -amount } },
    { session }
  );
  await Account.updateOne(
    { _id: destinationId },
    { $inc: { balance: amount } },
    { session }
  );
});
```

Operations must use the session to participate in the transaction. Check that the source account matched and update logic prevents overdrafts; the short sample needs additional result checking and domain rules in a real transfer service.

## 3. Use the session on every operation

A common bug is forgetting `{ session }` on one query. That operation then runs outside the transaction. If using a manual session, always end it:

```js
const session = await mongoose.startSession();
try {
  session.startTransaction();
  await Order.create([{ customerId, status: 'pending' }], { session });
  await Inventory.updateOne({ _id: itemId }, { $inc: { stock: -1 } }, { session });
  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
} finally {
  await session.endSession();
}
```

A transaction callback helper handles commit/abort behavior for many ordinary cases and is usually easier to use. Follow the version-specific docs for retries and session behavior.

## 4. Keep transaction work database-focused

Do not send email, charge a payment card, or call unrelated network services inside a transaction callback. Transaction callbacks may be retried, so external side effects could happen more than once. Use an outbox pattern or another idempotent design for work that must coordinate with external systems.

## Exercises

1. What happens to a transaction's database changes when it aborts?
2. Why must every intended operation receive the session?
3. Why avoid charging a card inside a retryable transaction callback?

### Answers

1. The transaction's changes are rolled back.
2. Without the session, that operation runs outside the transaction boundary.
3. The callback may retry, causing the external charge to occur more than once.

## Challenge: order plus inventory

Within a transaction, create an order and decrement inventory only when stock is at least one. If no inventory document matches, abort and report an out-of-stock error. Ensure both operations use the same session.

### Solution outline

```js
await mongoose.connection.transaction(async (session) => {
  const result = await Inventory.updateOne(
    { _id: itemId, stock: { $gte: 1 } },
    { $inc: { stock: -1 } },
    { session }
  );
  if (result.modifiedCount !== 1) throw new Error('Out of stock');
  await Order.create([{ itemId, customerId, status: 'pending' }], { session });
});
```

## Key takeaways

- Transactions protect a group of database operations from partial commit.
- Use sessions consistently and choose a topology that supports transactions.
- Keep retryable transactions free of non-idempotent external side effects.

## Further reading

- [Mongoose Transactions](https://mongoosejs.com/docs/transactions.html)
- [MongoDB Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
