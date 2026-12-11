# Chapter 017: Indexes and Unique Constraints

## Learning goals

Understand how indexes speed selected queries, define schema indexes, and handle uniqueness correctly.

## 1. What an index does

Without a useful index, MongoDB may inspect many documents to answer a query. An index stores an ordered structure for selected fields, which can speed reads and sorting. Indexes consume storage and add work to inserts and updates, so index fields that match important query patterns rather than indexing everything.

## 2. Define indexes

```js
const userSchema = new mongoose.Schema({
  email: { type: String, required: true },
  status: { type: String, required: true },
  createdAt: Date
});

userSchema.index({ email: 1 }, { unique: true });
userSchema.index({ status: 1, createdAt: -1 });
```

A compound index's field order matters. An index on `{ status: 1, createdAt: -1 }` can help queries that filter by `status` and then sort by `createdAt`, but may not serve every query that only filters on `createdAt`.

## 3. `unique` is an index option, not a validator

`unique: true` requests a MongoDB unique index. It is not a Mongoose validator. Two concurrent requests may both pass application validation and race to insert; the database index ensures only one succeeds. Catch the duplicate-key error (often code `11000`) and translate it into a useful response.

```js
try {
  await User.create({ email: 'mina@example.com', status: 'active' });
} catch (error) {
  if (error.code === 11000) {
    throw new Error('That email is already registered');
  }
  throw error;
}
```

Before adding a unique index to an existing collection, find and resolve duplicates. Index builds can fail if existing data violates uniqueness.

## 4. Manage indexes deliberately

Mongoose can create indexes based on schema configuration, which is convenient in development. In production, index creation should be planned because building indexes can affect database resources and deployment operations. Confirm index behavior for your environment and manage critical indexes deliberately.

## 5. Verify query plans

Use MongoDB's explain facilities to inspect whether a query uses an index and how much work it performs. Benchmark with realistic data; an index that helps a tiny development database may not have the expected effect at production scale.

## Exercises

1. What does a unique index guarantee during concurrent writes?
2. Is `unique: true` an ordinary Mongoose validator?
3. Why avoid creating an index on every field?

### Answers

1. The database will not allow duplicate indexed values, even if concurrent app requests race.
2. No. It requests a MongoDB unique index.
3. Indexes use storage and add cost to writes and maintenance.

## Challenge: unique usernames

Define a normalized username with a unique index, describe how to handle duplicate-key errors, and state what to do before adding the index to a collection that already has data.

### Solution outline

```js
const schema = new mongoose.Schema({
  username: { type: String, required: true, trim: true, lowercase: true }
});
schema.index({ username: 1 }, { unique: true });
```

Before deploying, detect and resolve existing duplicates. In application code, catch MongoDB duplicate-key error code `11000` and return a conflict response.

## Key takeaways

- Indexes improve specific reads but add write/storage costs.
- Compound index order should reflect real filter/sort patterns.
- Uniqueness must be enforced by the database index; handle duplicate errors.

## Further reading

- [Mongoose Indexes](https://mongoosejs.com/docs/guide.html#indexes)
- [MongoDB Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [MongoDB explain](https://www.mongodb.com/docs/manual/reference/method/cursor.explain/)
