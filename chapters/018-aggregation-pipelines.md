# Chapter 018: Aggregation Pipelines

## Learning goals

Use aggregation to filter, group, calculate, and reshape data inside MongoDB.

## 1. A pipeline has ordered stages

A pipeline passes documents through stages. Each stage transforms the current input and sends results to the next stage. Common stages include `$match`, `$project`, `$group`, `$sort`, `$limit`, and `$lookup`.

```js
const totals = await Order.aggregate([
  { $match: { status: 'paid' } },
  { $group: { _id: '$customerId', orderCount: { $sum: 1 }, revenue: { $sum: '$total' } } },
  { $sort: { revenue: -1 } },
  { $limit: 10 }
]);
```

This returns the ten customers with the highest paid-order totals. Aggregation results are plain JavaScript objects, not hydrated Mongoose documents by default.

## 2. Filter early and project thoughtfully

Place selective `$match` stages early so later stages handle fewer documents. Use `$project` to keep only required fields. MongoDB can optimize pipelines, but a clear order helps readers and often improves work performed.

```js
const summary = await Event.aggregate([
  { $match: { createdAt: { $gte: start, $lt: end } } },
  { $project: { category: 1, amount: 1 } },
  { $group: { _id: '$category', amount: { $sum: '$amount' } } }
]);
```

Aggregation pipelines do not receive the same automatic casting behavior as ordinary Mongoose query filters. Convert values such as string IDs and dates to the expected BSON types before building stages.

## 3. Lookup for cross-collection results

```js
const rows = await Order.aggregate([
  { $match: { status: 'paid' } },
  { $lookup: {
      from: 'customers',
      localField: 'customerId',
      foreignField: '_id',
      as: 'customer'
  } },
  { $unwind: { path: '$customer', preserveNullAndEmptyArrays: true } },
  { $project: { total: 1, customerName: '$customer.name' } }
]);
```

`from` is a MongoDB collection name. `$lookup` produces an array; `$unwind` can turn each match into an individual field. Be mindful of missing matches and response size.

## 4. Handle empty results and numeric precision

`$group` returns no group for no matching input. Your code should handle an empty array. For money, avoid careless floating-point arithmetic; choose an appropriate representation such as integer minor units or MongoDB Decimal128 and understand conversion rules.

## Exercises

1. Which stage filters documents?
2. What shape does `$lookup` add by default?
3. Are aggregation results hydrated Mongoose documents?

### Answers

1. `$match`.
2. An array at the path specified by `as`.
3. No, they are plain result objects by default.

## Challenge: monthly sales report

Build a pipeline that matches completed orders since the beginning of a month, groups by customer, sums order count and total, and returns the top five by total.

### Example solution

```js
const report = await Order.aggregate([
  { $match: { status: 'completed', createdAt: { $gte: monthStart } } },
  { $group: { _id: '$customerId', orders: { $sum: 1 }, total: { $sum: '$total' } } },
  { $sort: { total: -1 } },
  { $limit: 5 }
]);
```

## Key takeaways

- Aggregation pipelines transform data through ordered stages.
- Filter early, cast pipeline values deliberately, and handle empty results.
- Aggregation is powerful; select only fields needed by the report.

## Further reading

- [Mongoose Aggregate API](https://mongoosejs.com/docs/api/aggregate.html)
- [MongoDB Aggregation](https://www.mongodb.com/docs/manual/aggregation/)
