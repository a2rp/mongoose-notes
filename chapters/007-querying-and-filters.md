# Chapter 007: Querying and Filters

## Learning goals

Build safe MongoDB filters, use comparison and logical operators, and execute Mongoose queries predictably.

## 1. Filters describe what to match

```js
const affordable = await Product.find({ price: { $lt: 25 } });
const active = await Product.find({ active: true, category: 'books' });
```

Fields in one ordinary filter are combined as an AND. Comparison operators include `$gt`, `$gte`, `$lt`, `$lte`, `$ne`, and `$in`.

```js
const recent = await Article.find({ publishedAt: { $gte: startDate } });
const selected = await Product.find({ category: { $in: ['books', 'games'] } });
```

Use `$or` when either condition can match:

```js
const matches = await User.find({
  $or: [{ role: 'editor' }, { invitedBy: adminId }]
});
```

## 2. Query builder methods

Mongoose queries are chainable:

```js
const articles = await Article.find({ published: true })
  .where('views').gte(100)
  .select('title views publishedAt')
  .sort({ publishedAt: -1 })
  .limit(20)
  .exec();
```

`exec()` returns a promise and makes the point of execution clear. You may also `await` a query directly. A Mongoose Query is thenable, but do not execute the same query object multiple times; create a new query or clone it when necessary.

## 3. Query casting

Mongoose may cast filter values based on the schema. A string that looks like an ObjectId may be cast for an ObjectId path. Invalid values can produce a cast error when the query executes. Validate route parameters and return a useful client error rather than exposing raw internal errors.

## 4. Never pass arbitrary client filters blindly

This is risky:

```js
// Avoid: client controls arbitrary MongoDB operators and fields.
const results = await User.find(req.query);
```

Instead, build a filter from a small allowlist of validated inputs:

```js
const filter = {};
if (typeof req.query.role === 'string' && ['reader', 'editor'].includes(req.query.role)) {
  filter.role = req.query.role;
}
const results = await User.find(filter);
```

This limits unexpected operator injection, prevents querying private fields, and keeps the API behavior intentional. Authorization must still be enforced separately.

## 5. Projection and sorting

Use projection to retrieve only fields needed by the operation:

```js
const summaries = await User.find({ active: true })
  .select('displayName avatar')
  .sort({ displayName: 1 });
```

Do not return password hashes or private tokens just because they exist in a document. Sort fields should be chosen from an allowlist when clients can request sorting.

## Exercises

1. What does `{ role: 'editor', active: true }` mean?
2. Which operator matches a field against one of several values?
3. Why should an API not blindly pass `req.query` into `Model.find()`?

### Answers

1. Both conditions must match.
2. `$in`.
3. It can expose unintended fields/operators and create unsafe or overly broad queries. Build a validated allowlisted filter.

## Challenge: safe product search

Accept optional `category` and `maxPrice` inputs. Only accept a known category, parse `maxPrice` as a finite non-negative number, select public fields, sort by price ascending, and limit results to 20.

### Example solution

```js
async function searchProducts({ category, maxPrice }) {
  const filter = {};
  const categories = ['books', 'games', 'home'];
  if (category && categories.includes(category)) filter.category = category;
  if (maxPrice !== undefined) {
    const price = Number(maxPrice);
    if (!Number.isFinite(price) || price < 0) throw new Error('Invalid maxPrice');
    filter.price = { $lte: price };
  }
  return Product.find(filter)
    .select('name category price')
    .sort({ price: 1 })
    .limit(20)
    .exec();
}
```

## Key takeaways

- MongoDB filters combine conditions and support comparison/logical operators.
- Chain selection, sort, and limit to express what the application needs.
- Build filters from validated, allowlisted input; enforce authorization independently.

## Further reading

- [Mongoose Queries](https://mongoosejs.com/docs/queries.html)
- [MongoDB Query Operators](https://www.mongodb.com/docs/manual/reference/operator/query/)
