# Chapter 025: Express API Integration

## Learning goals

Connect Mongoose models to Express routes safely, validate request input, and return predictable responses.

## 1. Separate route, service, and model responsibilities

An Express route receives HTTP input. A service can apply business rules. Mongoose models validate and access stored data. Small applications may combine some layers, but keeping responsibilities clear helps as a project grows.

```js
const express = require('express');
const router = express.Router();

router.get('/books/:id', async (req, res, next) => {
  try {
    const book = await Book.findById(req.params.id).select('title author').lean();
    if (!book) return res.status(404).json({ error: 'Book not found' });
    return res.json({ data: book });
  } catch (error) {
    return next(error);
  }
});
```

Use async error handling compatible with your installed Express version. Forward unexpected failures to centralized error middleware.

## 2. Validate inputs before querying

Route parameters and body values are untrusted. Validate ObjectId syntax, type/length limits, allowed fields, and authorization before acting. Never pass `req.body` directly to a model if clients could set privileged fields such as `role` or `ownerId`.

```js
router.post('/books', async (req, res, next) => {
  try {
    const { title, author } = req.body;
    if (typeof title !== 'string' || title.trim().length < 1) {
      return res.status(400).json({ error: 'Title is required' });
    }
    const book = await Book.create({ title: title.trim(), author });
    return res.status(201).json({ data: { id: book.id, title: book.title } });
  } catch (error) {
    return next(error);
  }
});
```

In production, use a request-validation library or well-tested validators. Schema validation is another layer, not authorization.

## 3. Update with an allowlist

Avoid mass assignment:

```js
// Risky: client may set fields the endpoint should control.
await Book.findByIdAndUpdate(req.params.id, req.body);
```

Instead, construct an update from allowed fields:

```js
const update = {};
if (typeof req.body.title === 'string') update.title = req.body.title.trim();
if (typeof req.body.author === 'string') update.author = req.body.author.trim();
const book = await Book.findByIdAndUpdate(req.params.id, update, {
  new: true,
  runValidators: true,
  select: 'title author'
});
```

Check authorization and ownership before returning or changing a document.

## 4. Central error middleware

Map expected validation, cast, duplicate-key, and missing-document outcomes to safe responses. Unexpected errors should be logged internally with request context and redaction, while the client sees a generic server error. Never expose stack traces in production responses.

## Exercises

1. Why is `req.body` untrusted?
2. What does a 404 mean in the book lookup example?
3. Why use an allowlisted update object?

### Answers

1. It is controlled by the client and may contain invalid or privileged fields.
2. The ID was valid enough to query, but no matching book exists.
3. To prevent mass assignment of fields this endpoint should not let the caller change.

## Challenge: secure book update route

Implement `PATCH /books/:id` that accepts only `title` and `author`, validates them, returns 404 if no book matches, runs update validators, and forwards unexpected errors.

### Example solution

```js
router.patch('/books/:id', async (req, res, next) => {
  try {
    const update = {};
    if (req.body.title !== undefined) {
      if (typeof req.body.title !== 'string' || !req.body.title.trim()) return res.status(400).json({ error: 'Invalid title' });
      update.title = req.body.title.trim();
    }
    if (req.body.author !== undefined) {
      if (typeof req.body.author !== 'string') return res.status(400).json({ error: 'Invalid author' });
      update.author = req.body.author.trim();
    }
    const book = await Book.findByIdAndUpdate(req.params.id, update, { new: true, runValidators: true });
    if (!book) return res.status(404).json({ error: 'Book not found' });
    return res.json({ data: book });
  } catch (error) { return next(error); }
});
```

Add authorization and a request schema validator in a real API.

## Key takeaways

- Validate input and authorization before database writes.
- Construct update objects from an allowlist.
- Keep API error responses stable and safe.

## Further reading

- [Mongoose Models](https://mongoosejs.com/docs/models.html)
- [Express Error Handling](https://expressjs.com/en/guide/error-handling.html)
