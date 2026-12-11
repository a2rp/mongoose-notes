# Chapter 029: Connection Pooling and Reliability

## Learning goals

Understand that a Mongoose connection manages a driver connection pool, reuse it across requests, and configure reliability intentionally.

## 1. Reuse a connection

A web server should generally connect once during startup and reuse the Mongoose connection for incoming requests. Do not call `mongoose.connect()` on every HTTP request. Each model query uses the connection associated with its model.

```js
async function start() {
  await mongoose.connect(process.env.MONGODB_URI, {
    maxPoolSize: 10
  });
  app.listen(process.env.PORT || 3000);
}
```

The MongoDB driver maintains connections to serve concurrent operations. Pool sizing depends on workload, database limits, number of app instances, and query duration. A larger pool is not automatically faster.

## 2. Timeouts and availability

Connection options can control server selection, socket behavior, and pool settings. Do not copy random values without understanding the tradeoff: very short timeouts cause avoidable failures, while very long timeouts can make requests hang. Consult the driver/Mongoose version docs and set application-level request deadlines too.

## 3. Retry thoughtfully

Transient network issues can happen. Retry only operations where retrying is safe, and use bounded retry policies with backoff. Writes that are not idempotent can happen twice if blindly retried. Use unique request keys or idempotency design when repeated requests could create duplicate effects.

## 4. Health checks

A liveness check answers whether the process is running. A readiness check answers whether it can serve its required work, which may include database connectivity. Keep health checks cheap and do not expose connection details publicly.

## 5. Shutdown cleanly

On process termination, stop accepting new requests, allow in-flight requests to finish within a deadline, then close the MongoDB connection. This reduces interrupted work and helps deployments roll out cleanly.

## Exercises

1. Why should a server not create a fresh Mongoose connection for each request?
2. Does increasing pool size always improve throughput?
3. What risk comes from retrying a non-idempotent write blindly?

### Answers

1. It wastes connection setup, consumes server resources, and may exhaust connection limits.
2. No. It depends on workload and can increase resource pressure.
3. The action may happen twice and create duplicate side effects.

## Challenge: startup and readiness

Design startup so the HTTP server starts only after MongoDB connects. Describe a readiness endpoint and graceful shutdown behavior.

### Example solution outline

```js
async function start() {
  await mongoose.connect(process.env.MONGODB_URI);
  const server = app.listen(port);
  process.once('SIGTERM', async () => {
    server.close(async () => {
      await mongoose.disconnect();
      process.exit(0);
    });
  });
}
```

A readiness endpoint should report ready only while required dependencies are usable; it should not return secrets or internal topology details.

## Key takeaways

- Reuse a small number of long-lived connections and let the driver pool manage operations.
- Tune pools/timeouts based on measured workload and service limits.
- Make retries safe, health checks intentional, and shutdown graceful.

## Further reading

- [Mongoose Connections](https://mongoosejs.com/docs/connections.html)
- [MongoDB Node.js Driver Connection Pools](https://www.mongodb.com/docs/drivers/node/current/connect/connection-options/connection-pools/)
