# Chapter 021: Errors and Duplicate Key Handling

## Learning goals

Recognize common Mongoose/MongoDB error classes, handle expected failures, and return safe application responses.

## 1. Common error categories

- `ValidationError`: one or more schema validators failed.
- `CastError`: a value could not be converted to the schema path type.
- Duplicate-key error: MongoDB rejected a write that violates a unique index, commonly error code `11000`.
- Connection/timeout errors: the app could not communicate with MongoDB as expected.

Handle errors based on their type and context rather than matching fragile message strings.

## 2. Handle a missing document separately

```js
const user = await User.findById(id);
if (!user) {
  // Return a not-found result from your service/controller.
}
```

A valid ID with no matching record is not the same as an invalid ID that causes a cast error. Your API can map these to different client responses if appropriate.

## 3. Handle validation and duplicate keys

```js
try {
  await User.create({ email, displayName });
} catch (error) {
  if (error.name === 'ValidationError') {
    return { kind: 'invalid-input', messages: Object.values(error.errors).map(e => e.message) };
  }
  if (error.code === 11000) {
    return { kind: 'conflict', message: 'That value is already in use' };
  }
  throw error;
}
```

A duplicate-key error often includes key details. Avoid echoing sensitive values in public messages. Do not mistake a unique index error for a Mongoose validator failure.

## 4. Centralize error mapping

Keep database errors at the persistence/service boundary and map them into application errors. At the HTTP boundary, choose appropriate status codes and a stable response shape. Log diagnostic details internally with redaction; never expose stack traces, credentials, or raw database errors to users.

## 5. Handle asynchronous errors

Always await database operations or return their promises. If an async handler starts a query without awaiting it, failures may escape the intended error handler. Add tests for expected failure cases as well as successful reads/writes.

## Exercises

1. Which error commonly represents a schema validation failure?
2. What does error code `11000` usually signal?
3. Should a raw database stack trace be sent to an API client?

### Answers

1. `ValidationError`.
2. A duplicate-key/index constraint violation.
3. No. Return a safe, stable message and log redacted diagnostic details internally.

## Challenge: register with duplicate email

Write a registration service that validates inputs, creates a user, maps Mongoose validation to `invalid-input`, maps duplicate email to `conflict`, and rethrows unknown failures.

### Example solution

```js
async function registerUser(input) {
  try {
    const user = await User.create(input);
    return { kind: 'created', user };
  } catch (error) {
    if (error.name === 'ValidationError') return { kind: 'invalid-input' };
    if (error.code === 11000) return { kind: 'conflict' };
    throw error;
  }
}
```

The HTTP controller should map these service results to response codes and omit private fields.

## Key takeaways

- Distinguish validation, cast, duplicate-key, missing-record, and connection failures.
- Unique indexes fail at the database layer; handle duplicate errors explicitly.
- Map errors safely at application boundaries.

## Further reading

- [Mongoose Validation](https://mongoosejs.com/docs/validation.html)
- [MongoDB Error Codes](https://www.mongodb.com/docs/manual/reference/error-codes/)
