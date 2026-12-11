# Chapter 033: Deployment and Environment Configuration

## Learning goals

Prepare a Mongoose application for deployment with safe configuration, database connectivity, and a controlled release process.

## 1. Configure each environment separately

Local, test, staging, and production environments should use separate database URIs and credentials. Provide environment variables through your hosting platform or secret manager. Do not commit production `.env` files or copy production data into development without an approved privacy-safe process.

```js
const required = ['MONGODB_URI'];
for (const key of required) {
  if (!process.env[key]) throw new Error(`Missing required environment variable: ${key}`);
}
```

Validate configuration at startup so the service fails clearly instead of discovering missing settings during a request.

## 2. Use secure connectivity

For hosted MongoDB, follow the provider's current TLS, IP/network access, and authentication instructions. Restrict access to application networks, use a least-privilege database account, and rotate credentials when exposed. Never print connection strings in logs.

## 3. Start only when ready

Connect before opening the HTTP listener if database access is required for serving requests. Configure readiness checks that reflect required dependencies. Keep liveness checks simple so a temporary database outage does not trigger a restart storm unless that is your intended recovery policy.

## 4. Deploy schema and index changes safely

Coordinate application releases with migrations and index creation. New code may run alongside old code during a rolling deploy; use compatible schema transitions and backfills. Avoid relying on automatic production index creation without reviewing resource and rollout impact.

## 5. Monitor and shut down gracefully

Track connection failures, query latency, error rates, pool saturation, and slow operations. Redact personal information and secrets. On shutdown, stop accepting requests, wait for in-flight work, then disconnect. Set reasonable request and shutdown deadlines.

## Exercises

1. Why should production use credentials separate from development?
2. Why is startup configuration validation helpful?
3. What should a graceful shutdown do before disconnecting MongoDB?

### Answers

1. To isolate access, reduce accidental damage, and apply environment-appropriate privileges.
2. It catches missing/invalid configuration before user requests arrive.
3. Stop accepting new requests and allow in-flight work to finish within a deadline.

## Challenge: deployment readiness checklist

Write a checklist for a Mongoose app release covering secrets, connectivity, indexes, readiness, monitoring, and rollback.

### Example answer

- Required environment values validated; secrets are not in the repository or logs.
- Database user has least privilege; network access and TLS are configured.
- Migration and index changes tested against a representative copy.
- Readiness reflects database dependency; liveness is not overly sensitive.
- Latency/error/connection metrics and redacted logs are available.
- Rollback or forward-fix plan and backup/recovery path are documented.

## Key takeaways

- Treat database configuration and credentials as environment-specific secrets.
- Plan schema migrations and indexes as part of the release.
- Observe the service and close connections gracefully during shutdown.

## Further reading

- [Mongoose Connections](https://mongoosejs.com/docs/connections.html)
- [MongoDB Security Checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/)
- [MongoDB Production Notes](https://www.mongodb.com/docs/manual/administration/production-notes/)
