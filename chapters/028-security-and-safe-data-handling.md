# Chapter 028: Security and Safe Data Handling

## Learning goals

Protect credentials, validate input, scope database operations to the authenticated user, and avoid common unsafe query patterns.

## 1. Protect connection credentials

Load database URIs from environment/secret management. Do not commit credentials, paste them into logs, or expose them in client-side code. Use separate least-privilege database users for development, tests, and production.

## 2. Validate and allowlist input

Treat route parameters, query strings, and request bodies as untrusted. Validate their types, ranges, lengths, and allowed fields. Do not pass arbitrary user-supplied objects as MongoDB filters or updates.

```js
const update = {};
if (typeof input.displayName === 'string' && input.displayName.length <= 80) {
  update.displayName = input.displayName.trim();
}
```

This prevents mass assignment and unexpected operators. Use a request-validation library or explicit schema at the API boundary.

## 3. Scope by authorization

Authentication says who is calling; authorization says which records that caller may access. Scope a query with the authenticated principal:

```js
const document = await Document.findOne({
  _id: documentId,
  ownerId: req.user.id
});
```

Do not rely on a client-provided `ownerId`. Apply authorization to reads, updates, and deletes, not just creation.

## 4. Protect sensitive fields and responses

Never include password hashes, reset tokens, or private fields in normal responses. Use explicit projections and response mapping. A schema option such as `select: false` may help avoid accidental selection, but it is not a security boundary if application code can explicitly request the field.

Passwords must be hashed with an appropriate password-hashing library before storage; never store plaintext. Mongoose does not automatically secure passwords or authorize database operations.

## 5. Operational security

Use TLS for remote database connections, restrict network access, rotate exposed credentials, keep dependencies updated, and avoid verbose debug logs in production. Backups and least-privilege access are part of protecting data too.

## Exercises

1. Can a schema validate that a caller owns a document?
2. Why should an update be constructed from an allowlist?
3. Does `select: false` alone guarantee a secret can never be returned?

### Answers

1. No. Ownership is an authorization rule enforced by application logic and scoped queries.
2. To prevent callers from changing privileged or unexpected fields.
3. No. Code may explicitly select it; treat it as a safety aid, not a full security boundary.

## Challenge: owner-only update

Write a query that updates a user's own task title and returns the updated task, but cannot change `ownerId` or `done`. Include the authenticated ID in the filter and run validators.

### Solution

```js
const task = await Task.findOneAndUpdate(
  { _id: taskId, ownerId: req.user.id },
  { $set: { title: validatedTitle } },
  { new: true, runValidators: true, select: 'title done createdAt' }
);
```

Check for `null` and return a not-found/forbidden response consistent with your API policy.

## Key takeaways

- Mongoose is not an authorization or secret-management system.
- Validate and allowlist client input; scope operations to the authenticated user.
- Project and map API responses to keep sensitive fields private.

## Further reading

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [MongoDB Security Checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/)
- [Mongoose SchemaTypes: select](https://mongoosejs.com/docs/schematypes.html)
