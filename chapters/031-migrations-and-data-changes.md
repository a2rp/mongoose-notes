# Chapter 031: Migrations and Data Changes

## Learning goals

Change stored data safely when application schemas evolve and understand why changing a Mongoose schema alone does not rewrite existing documents.

## 1. Schema changes are not data migrations

Adding a new schema path may affect how future Mongoose documents are handled, but existing MongoDB documents are not automatically transformed just because the schema file changed. Plan how old records will be read and updated.

## 2. Use small, repeatable migration steps

A migration should be versioned, reviewed, and safe to run in a controlled environment. Typical steps:

1. Back up or ensure recovery is possible.
2. Test against a representative copy.
3. Deploy code that can handle both old and new forms if needed.
4. Backfill in bounded batches.
5. Verify counts and sample values.
6. Remove compatibility code after rollout is complete.

## 3. Idempotency matters

A migration is idempotent when rerunning it does not corrupt or duplicate the result. Filter only records missing the new value and use `$set` with a deterministic calculation:

```js
await User.updateMany(
  { normalizedName: { $exists: false }, name: { $type: 'string' } },
  [{ $set: { normalizedName: { $toLower: { $trim: { input: '$name' } } } } }]
);
```

Aggregation pipeline updates depend on MongoDB server support and should be tested with your deployment version. For very large collections, process batches and track progress rather than issuing a single unbounded update.

## 4. Coordinate indexes and code rollout

Adding a unique index may fail if old records contain duplicates. Clean and verify the data before creating the index. During rolling deployments, maintain compatibility between old and new app versions while the migration runs.

## 5. Verify and record outcomes

Log migration start/end, counts, and failures without recording secrets. Provide a dry-run/reporting option for risky transformations. Document rollback or forward-fix strategy; some data transformations cannot be reversed exactly.

## Exercises

1. Does changing a schema file transform existing MongoDB records?
2. What does idempotent mean for a migration?
3. Why inspect duplicates before creating a unique index?

### Answers

1. No. Existing documents require an explicit migration if their stored data must change.
2. Running it more than once produces the same intended result without duplicate damage.
3. Existing duplicates can cause the unique index build to fail.

## Challenge: add a normalized username

Plan a migration that derives lowercase trimmed `normalizedUsername` from existing `username`, handles missing/invalid values, detects collisions, and only then enforces uniqueness.

### Solution outline

First report values and collisions without writing. Resolve collisions with a reviewed policy. Backfill missing values in batches using deterministic normalization. Verify no missing values or duplicates remain. Then create a unique index and deploy code that writes the normalized field consistently.

## Key takeaways

- Schema definitions do not rewrite data already stored.
- Migrations should be tested, bounded, idempotent, and observable.
- Prepare data before enforcing new indexes or constraints.

## Further reading

- [MongoDB Update Documents](https://www.mongodb.com/docs/manual/tutorial/update-documents/)
- [MongoDB Update with Aggregation Pipeline](https://www.mongodb.com/docs/manual/tutorial/update-documents-with-aggregation-pipeline/)
