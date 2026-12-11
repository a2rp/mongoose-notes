# Chapter 022: Timestamps, Versioning, and Concurrency

## Learning goals

Use timestamps, understand the version key, and prevent lost updates when multiple clients edit the same document.

## 1. Timestamps

```js
const noteSchema = new mongoose.Schema({ title: String, body: String }, { timestamps: true });
```

Mongoose maintains `createdAt` and `updatedAt` for supported operations. These fields help with sorting and display, but they do not by themselves provide a complete audit history.

## 2. Version key

Mongoose adds a version key (by default `__v`) to documents. It can help track document revisions and is used by Mongoose's optimistic concurrency features. Do not remove or repurpose it without understanding your app's update behavior.

## 3. The lost update problem

Two users load the same value. Person A changes it and saves. Person B then saves an older copy, overwriting A's change. This is a lost update.

Use optimistic concurrency to detect that the document changed since it was loaded:

```js
const schema = new mongoose.Schema(
  { title: String, body: String },
  { optimisticConcurrency: true }
);
```

When a stale document attempts to save, Mongoose can throw a version error. Catch it and ask the user to reload/merge rather than silently overwriting newer content.

## 4. Atomic updates and compare-and-set

For simple counters or state transitions, an atomic update with a condition can avoid a read-then-write race:

```js
const result = await Inventory.updateOne(
  { _id: itemId, stock: { $gte: quantity } },
  { $inc: { stock: -quantity } }
);
if (result.modifiedCount !== 1) throw new Error('Insufficient stock or item missing');
```

The condition and update execute atomically for the matched document. For more complex flows across records, use a transaction where appropriate.

## 5. Conflict handling is a product decision

When a version conflict occurs, you might reload the latest data, show a conflict message, merge non-overlapping fields, or let a user retry. Choose based on the data and workflow; do not blindly retry overwriting the latest version.

## Exercises

1. What does `updatedAt` tell you, and what does it not guarantee?
2. What user problem does optimistic concurrency help detect?
3. Why is a conditional `$inc` useful for inventory?

### Answers

1. The last update timestamp; it is not a complete immutable audit log.
2. That another write changed a document since the caller loaded it.
3. The stock condition and decrement happen atomically on the matched document.

## Challenge: prevent stale note edits

Enable optimistic concurrency on a note schema. Describe how a controller should respond if saving an old version fails.

### Solution

```js
const noteSchema = new mongoose.Schema(
  { title: String, body: String },
  { optimisticConcurrency: true, timestamps: true }
);
```

Catch the version conflict and return a conflict result so the UI can reload or offer a merge. Do not silently overwrite the latest content.

## Key takeaways

- Timestamps are useful metadata, not an audit log.
- Optimistic concurrency detects stale document writes.
- Atomic conditional updates prevent races for many single-document state changes.

## Further reading

- [Mongoose Guide: optimisticConcurrency](https://mongoosejs.com/docs/guide.html#optimisticConcurrency)
- [MongoDB Atomicity](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/)
