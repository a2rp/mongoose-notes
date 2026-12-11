# Chapter 019: Lean Queries and Performance

## Learning goals

Use `lean()` for read-only result paths, understand the tradeoff, and measure database performance instead of guessing.

## 1. Hydrated documents have extra behavior

Normal Mongoose queries return hydrated documents. They support change tracking, document methods, getters, virtuals, and `.save()`. That behavior is valuable when you need to edit a result.

For read-only API data, hydration may be unnecessary:

```js
const rows = await Product.find({ active: true })
  .select('name price')
  .lean()
  .exec();
```

`lean()` returns plain JavaScript objects, which usually use less CPU/memory. These objects do not have document methods such as `.save()`, and virtuals/getters/defaults are not applied in the same way unless configured or applied separately.

## 2. Use the right result for the job

```js
// Read-only response: lean can be suitable.
const summary = await Product.findById(id).select('name price').lean();

// Need to edit and save: use a hydrated document.
const product = await Product.findById(id);
if (product) {
  product.price = 12;
  await product.save();
}
```

Do not add `lean()` everywhere without checking the code that consumes the result. A function expecting document methods will fail with a plain object.

## 3. Other practical performance habits

- Add indexes that support actual filters and sorts.
- Bound result sets with `limit()` and pagination.
- Select only needed fields.
- Avoid N+1 query patterns; inspect population and loops.
- Reuse application connections rather than reconnecting per request.
- Measure with realistic data and database query plans.

## 4. Observe query behavior

Mongoose debug logging can help in development:

```js
mongoose.set('debug', true);
```

Do not blindly leave verbose query logging enabled in production; queries may contain personal or sensitive values and logs have costs. Prefer structured, redacted observability.

## Exercises

1. What does `lean()` return?
2. Can you call `.save()` on a lean result?
3. Name two performance practices besides using `lean()`.

### Answers

1. Plain JavaScript object(s), rather than hydrated Mongoose document(s).
2. No.
3. Examples: indexes, projection, bounded pagination, connection reuse, or avoiding N+1 queries.

## Challenge: optimize a catalogue endpoint

A page returns active products with name, price, and category ordered by newest. Make the query bounded and read-only, and list one measurement you would check before/after.

### Solution

```js
const products = await Product.find({ active: true })
  .select('name price category createdAt')
  .sort({ createdAt: -1, _id: -1 })
  .limit(30)
  .lean()
  .exec();
```

Check the query plan/index use and compare latency with representative data; ensure the API mapper does not rely on document virtuals or methods.

## Key takeaways

- `lean()` trades Mongoose document behavior for lighter plain objects.
- Use it for read-only work only when consumers need no hydration features.
- Profile the full query path and optimize based on evidence.

## Further reading

- [Faster Mongoose Queries with Lean](https://mongoosejs.com/docs/tutorials/lean.html)
- [Mongoose Queries](https://mongoosejs.com/docs/queries.html)
