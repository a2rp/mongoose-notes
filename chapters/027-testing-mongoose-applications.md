# Chapter 027: Testing Mongoose Applications

## Learning goals

Test model rules and service behavior, isolate test data, and avoid brittle tests that depend on a shared production database.

## 1. Test at more than one level

- **Unit tests:** pure helper functions and validation/response mapping.
- **Integration tests:** models and services against a dedicated test database.
- **API tests:** HTTP routes plus database behavior.

A schema can be inspected or a document validated without writing to the database:

```js
const user = new User({ email: 'not-an-email' });
const error = user.validateSync();
console.log(error?.errors.email?.message);
```

## 2. Use isolated test data

Use a dedicated test database or an ephemeral MongoDB test server. Never point a test suite at production. Clean up inserted records between tests or use a unique database per run. Ensure parallel test workers do not delete each other's data.

```js
beforeAll(async () => mongoose.connect(process.env.TEST_MONGODB_URI));
afterAll(async () => mongoose.disconnect());
afterEach(async () => User.deleteMany({}));
```

Adapt setup to your test runner and avoid relying on shared state.

## 3. Test behavior, not Mongoose internals

```js
test('rejects a missing title', async () => {
  const article = new Article({});
  await expect(article.validate()).rejects.toMatchObject({ name: 'ValidationError' });
});
```

Test your own contract: required fields, normalization, duplicate handling, missing records, pagination, and authorization. Avoid asserting internal error wording that may vary between versions unless it is part of your public contract.

## 4. Test unique indexes carefully

A uniqueness test requires the unique index to exist. In a fresh test database, ensure indexes are built before asserting duplicate behavior, or create required indexes in test setup. Clean up only after operations finish.

## 5. Keep tests deterministic

Use controlled timestamps, deterministic IDs where appropriate, and fixed fixtures. Do not rely on real external databases or network services for ordinary unit tests. Close connections and timers so the test process exits cleanly.

## Exercises

1. Why must tests not share a production database?
2. What does `validateSync()` allow you to test without doing?
3. What setup is needed to test uniqueness accurately?

### Answers

1. Tests could modify or delete real data and expose secrets.
2. It tests validation without a database write.
3. Ensure the unique index exists in the test database before testing duplicates.

## Challenge: test a create service

Write tests for a service that creates a user with normalized email, rejects missing email, and maps a duplicate email to a conflict outcome.

### Solution outline

Test a valid input and assert the stored email is lowercase; test invalid input and expect a validation result; create the same email twice and assert the second result is conflict. Use a dedicated test database and clean it between tests.

## Key takeaways

- Test schema rules, service outcomes, and API behavior at suitable levels.
- Use isolated test data and never point tests at production.
- Unique constraints require real indexes, and tests should establish them explicitly.

## Further reading

- [Mongoose Testing with Jest](https://mongoosejs.com/docs/jest.html)
- [Mongoose Validation](https://mongoosejs.com/docs/validation.html)
