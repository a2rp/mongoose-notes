# Chapter 032: Debugging and Observability

## Learning goals

Diagnose Mongoose problems with useful logs, distinguish query and application failures, and observe performance without exposing sensitive data.

## 1. Start with the failure category

Ask: did connection startup fail, did a query reject, did validation fail, did no document match, or did the application reject the request? The distinction guides the next check.

```js
try {
  const result = await Order.findById(orderId).exec();
  if (!result) console.log('Order not found');
} catch (error) {
  console.error('Order lookup failed', { name: error.name, code: error.code });
}
```

Avoid logging entire documents or raw query values if they may contain personal or secret data.

## 2. Enable query debug in development

```js
mongoose.set('debug', true);
```

This can show generated operations and help spot an unexpected collection or filter. Disable or carefully customize it outside development; query logs can be noisy and sensitive.

## 3. Check query shape and indexes

Inspect the filter, projection, sort, and result count. Use MongoDB explain plans for slow queries and compare them with expected index patterns. A slow endpoint may also come from repeated population, N+1 loops, serialization, or network latency rather than one query alone.

## 4. Add structured application context

Useful fields may include request ID, operation name, duration, and error category. Avoid logging passwords, complete database URIs, authentication tokens, or unnecessary personal fields. Apply retention and access controls to logs.

## 5. Make failures reproducible

Create a small test or script with representative data. Confirm the exact Mongoose version and MongoDB server version. A deterministic reproduction is more useful than repeated production experimentation.

## Exercises

1. What does a `null` result from `findById()` usually mean?
2. When is `mongoose.set('debug', true)` appropriate?
3. Name two non-query causes of a slow API endpoint.

### Answers

1. No document matched that ID (assuming the query completed successfully).
2. Local development or carefully controlled diagnosis with sensitive values protected.
3. Repeated population, N+1 queries, serialization, network latency, or application code.

## Challenge: add safe timing logs

Measure the duration of a product query and log the request ID, duration, and result count without logging the database URI or sensitive document fields.

### Solution

```js
const started = performance.now();
const products = await Product.find({ active: true }).select('name price').limit(20).lean();
logger.info({ requestId, durationMs: performance.now() - started, count: products.length }, 'product list loaded');
```

## Key takeaways

- Separate connection, query, validation, not-found, and application errors.
- Use debug logging temporarily and protect sensitive query data.
- Measure the whole endpoint and inspect query plans before optimizing.

## Further reading

- [Mongoose Debugging](https://mongoosejs.com/docs/api/mongoose.html#Mongoose.prototype.set())
- [MongoDB Explain](https://www.mongodb.com/docs/manual/reference/method/cursor.explain/)
