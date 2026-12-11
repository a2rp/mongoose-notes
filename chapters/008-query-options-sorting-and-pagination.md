# Chapter 008: Query Options, Sorting, and Pagination

## Learning goals

Return bounded, predictable result sets using projections, sorting, limits, and pagination.

## 1. Select only needed fields

```js
const cards = await Book.find({ available: true })
  .select('title author coverUrl')
  .exec();
```

Projection reduces unnecessary data transfer and helps prevent accidentally returning private fields. Choose the fields the feature needs. Be careful when mixing inclusion and exclusion projections; MongoDB has rules and exceptions, especially for `_id`.

## 2. Always use stable sorting

```js
const page = await Book.find({ available: true })
  .sort({ title: 1, _id: 1 })
  .limit(25)
  .exec();
```

A unique tie-breaker such as `_id` gives records with equal titles a deterministic order. Without stable sorting, records can appear on multiple pages or be skipped when the database changes.

## 3. Offset pagination

```js
const pageNumber = 2;
const pageSize = 25;
const results = await Book.find({ available: true })
  .sort({ createdAt: -1, _id: -1 })
  .skip((pageNumber - 1) * pageSize)
  .limit(pageSize)
  .exec();
```

Validate `pageNumber` and `pageSize`, set a maximum page size, and avoid trusting raw strings. Offset pagination is easy to understand but can become slower for very deep pages because the database must skip earlier results. Concurrent inserts can also shift page boundaries.

```js
function parsePage(value, fallback, max) {
  const number = Number(value);
  if (!Number.isInteger(number) || number < 1) return fallback;
  return Math.min(number, max);
}
```

## 4. Cursor pagination

For a large changing collection, use a cursor based on a stable sort key, often `_id` or a compound timestamp-plus-ID pair. Query for values after the last item from the previous page:

```js
const filter = lastId ? { _id: { $lt: lastId } } : {};
const items = await Message.find(filter)
  .sort({ _id: -1 })
  .limit(25)
  .select('text createdAt')
  .exec();
```

The client can send the last item's cursor for the next request. Production cursors should be validated and may be encoded or signed. For a custom sort such as `createdAt`, include `_id` as a tie-breaker and build the next-page filter against both fields correctly.

## 5. Avoid unbounded result sets

Do not return an entire collection from a public endpoint. Use `limit()` and consider response-size limits. If you need a total count, `countDocuments(filter)` can be useful, but counting every request may be expensive. Decide whether the interface needs an exact count or can use “more results available.”

## Exercises

1. Why include `_id` in a sort when sorting by `createdAt`?
2. What is a weakness of deep offset pagination?
3. Why cap the page size?

### Answers

1. It breaks ties and makes ordering stable.
2. Large skips can be inefficient, and concurrent changes can shift page boundaries.
3. To limit database work, memory use, and response sizes.

## Challenge: validated page helper

Write a helper that accepts a page query parameter, defaults to page 1, rejects decimals/negative numbers, caps page size at 50, and returns 10 items per page sorted newest first.

### Example solution

```js
function positiveInt(value, fallback) {
  const n = Number(value);
  return Number.isInteger(n) && n > 0 ? n : fallback;
}
async function listArticles(rawPage) {
  const page = positiveInt(rawPage, 1);
  const size = 10;
  return Article.find({ published: true })
    .sort({ createdAt: -1, _id: -1 })
    .skip((page - 1) * size)
    .limit(Math.min(size, 50))
    .select('title createdAt')
    .exec();
}
```

## Key takeaways

- Combine projection, deterministic sorting, and a bounded limit.
- Offset pagination is simple; cursor pagination can scale better for deep, changing lists.
- Validate pagination inputs and never expose unbounded query results.

## Further reading

- [Mongoose Queries](https://mongoosejs.com/docs/queries.html)
- [MongoDB cursor methods](https://www.mongodb.com/docs/manual/reference/method/js-cursor/)
