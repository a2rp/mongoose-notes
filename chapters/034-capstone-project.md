# Chapter 034: Capstone Project — Build a Notes API

## Project goal

Build a small Express API for personal notes using Mongoose. Practice schemas, CRUD, validation, pagination, ownership, errors, and tests. The examples are a learning foundation; add authentication middleware and production-grade request validation before exposing an API publicly.

## 1. Data model

Each note has an owner, title, body, archive state, and timestamps. The owner is an ObjectId reference, and queries must always scope records to the authenticated user.

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const noteSchema = new Schema({
  ownerId: { type: Schema.Types.ObjectId, ref: 'User', required: true, index: true },
  title: { type: String, required: true, trim: true, minlength: 1, maxlength: 120 },
  body: { type: String, default: '', maxlength: 10000 },
  archived: { type: Boolean, default: false }
}, { timestamps: true });

noteSchema.index({ ownerId: 1, updatedAt: -1, _id: -1 });
const Note = mongoose.model('Note', noteSchema);
```

The compound index supports an owner's recent-note list. Verify actual query plans with representative data.

## 2. Service functions

```js
async function createNote(ownerId, input) {
  if (typeof input.title !== 'string' || !input.title.trim()) {
    throw Object.assign(new Error('Title is required'), { kind: 'invalid-input' });
  }
  return Note.create({
    ownerId,
    title: input.title.trim(),
    body: typeof input.body === 'string' ? input.body : ''
  });
}

async function listNotes(ownerId, { page = 1, limit = 20 } = {}) {
  const safePage = Number.isInteger(page) && page > 0 ? page : 1;
  const safeLimit = Number.isInteger(limit) && limit > 0 ? Math.min(limit, 50) : 20;
  return Note.find({ ownerId, archived: false })
    .select('title body archived createdAt updatedAt')
    .sort({ updatedAt: -1, _id: -1 })
    .skip((safePage - 1) * safeLimit)
    .limit(safeLimit)
    .lean()
    .exec();
}

async function updateNote(ownerId, noteId, input) {
  const update = {};
  if (input.title !== undefined) {
    if (typeof input.title !== 'string' || !input.title.trim()) {
      throw Object.assign(new Error('Invalid title'), { kind: 'invalid-input' });
    }
    update.title = input.title.trim();
  }
  if (input.body !== undefined) {
    if (typeof input.body !== 'string') throw Object.assign(new Error('Invalid body'), { kind: 'invalid-input' });
    update.body = input.body;
  }
  return Note.findOneAndUpdate(
    { _id: noteId, ownerId },
    { $set: update },
    { new: true, runValidators: true, select: 'title body archived updatedAt' }
  ).exec();
}

async function archiveNote(ownerId, noteId) {
  return Note.findOneAndUpdate(
    { _id: noteId, ownerId },
    { $set: { archived: true } },
    { new: true, runValidators: true }
  ).exec();
}
```

The owner filter prevents one user's ID from updating another person's note. The caller must obtain `ownerId` from verified authentication middleware, never from the request body.

## 3. Route outline

```js
router.post('/notes', requireAuth, async (req, res, next) => {
  try {
    const note = await createNote(req.user.id, req.body);
    res.status(201).json({ data: { id: note.id, title: note.title, body: note.body } });
  } catch (error) { next(error); }
});

router.get('/notes', requireAuth, async (req, res, next) => {
  try {
    const data = await listNotes(req.user.id, {
      page: Number(req.query.page),
      limit: Number(req.query.limit)
    });
    res.json({ data });
  } catch (error) { next(error); }
});
```

Add routes for `PATCH /notes/:id` and `DELETE` or archive behavior. Validate IDs and request bodies with a runtime validator. Return 404 when an owner-scoped query matches nothing. Avoid revealing whether another user's note exists.

## 4. Error mapping

Map `invalid-input` and Mongoose validation errors to a 400 response; cast errors for IDs to a client error; missing owner-scoped records to 404; duplicate key errors to 409 when relevant; and unexpected errors to a generic 500 response. Log details with request ID and redaction, not secrets or full private documents.

## 5. Tests to write

1. A valid note is created with the authenticated owner.
2. Blank titles are rejected.
3. User A cannot read/update/archive User B's note.
4. Pagination has a maximum limit and stable sort.
5. Updating an unknown ID returns not found.
6. An API response does not expose owner-only/private fields.

Use a dedicated test database. Never run destructive test cleanup against production.

## Exercises

1. Why does `updateNote()` include both note ID and owner ID in its filter?
2. Why should `ownerId` not come from `req.body`?
3. Why use a maximum page size and a tie-breaker sort?

### Answers

1. It makes the operation owner-scoped and prevents cross-user modification.
2. A client could claim another user's identity; the trusted value comes from verified auth context.
3. The maximum bounds work/response size; the tie-breaker keeps ordering deterministic.

## Final challenge

Add a search endpoint that supports a validated title search, includes only the authenticated user's active notes, returns at most 20 results, and uses a safe projection. Add tests for invalid search input and cross-user isolation.

### Example solution outline

```js
async function searchNotes(ownerId, rawTerm) {
  if (typeof rawTerm !== 'string' || rawTerm.trim().length < 2 || rawTerm.length > 80) {
    throw Object.assign(new Error('Invalid search term'), { kind: 'invalid-input' });
  }
  const escaped = rawTerm.trim().replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  return Note.find({ ownerId, archived: false, title: new RegExp(escaped, 'i') })
    .select('title updatedAt')
    .sort({ updatedAt: -1, _id: -1 })
    .limit(20)
    .lean();
}
```

For larger search needs, consider MongoDB text or dedicated search features rather than regex scans.

## Completion checklist

- [ ] Connection and secrets come from environment configuration.
- [ ] Model validation and request validation are both present.
- [ ] Reads and writes are scoped to the authenticated owner.
- [ ] Pagination and response shapes are bounded.
- [ ] Expected errors map to stable safe responses.
- [ ] Tests use isolated test data and cover authorization.
- [ ] Indexes are reviewed against real query plans.

## Further reading

- [Mongoose Models](https://mongoosejs.com/docs/models.html)
- [Mongoose Validation](https://mongoosejs.com/docs/validation.html)
- [Mongoose Queries](https://mongoosejs.com/docs/queries.html)
