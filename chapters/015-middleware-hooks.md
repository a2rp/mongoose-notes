# Chapter 015: Middleware and Hooks

## Learning goals

Use pre/post middleware for focused document, query, model, or aggregate lifecycle work, and understand when hooks do not run.

## 1. Middleware runs around operations

Mongoose middleware (also called hooks) lets a schema run code before or after supported operations. There are document, query, model, and aggregate middleware types. Choose the hook type that matches the operation.

```js
const userSchema = new mongoose.Schema({
  email: { type: String, required: true, lowercase: true },
  displayName: String
});

userSchema.pre('validate', function() {
  if (this.displayName) this.displayName = this.displayName.trim();
});
```

The document is available as `this` in document middleware. Middleware must be registered before compiling the model, because `mongoose.model()` compiles a copy of the schema.

## 2. Async pre hooks

```js
userSchema.pre('save', async function() {
  this.displayName = this.displayName?.trim();
});
```

Mongoose waits for an async middleware promise. If the promise rejects, the operation rejects. Prefer ordinary `async`/`return` error behavior over callback-style `next()` unless working with an API that specifically requires it.

## 3. Query middleware has a query as `this`

```js
userSchema.pre('find', function() {
  this.where({ deletedAt: null });
});
```

In query middleware, `this` is a Query, not a document. You can inspect or adjust the filter with query methods. A soft-delete filter like this must be designed carefully so administrative queries can intentionally include deleted records.

## 4. Save hooks do not run for every update

Loading a document, modifying it, then `save()` runs document validation/save middleware. `updateOne()` or `findOneAndUpdate()` uses query middleware and does not automatically run `save()` middleware. `create()` triggers save hooks for created documents, while bulk operations have their own behavior. Choose methods and hooks based on verified application needs.

## 5. Keep hooks focused

Useful hook work can include normalization, invariants close to the document, or simple auditing metadata. Avoid hiding large business workflows, request-specific behavior, or fragile external network calls in hooks. Explicit service functions are usually easier to test and reason about.

## Exercises

1. What does `this` refer to in document middleware?
2. Does `findOneAndUpdate()` automatically run `pre('save')`?
3. When should middleware be registered relative to model compilation?

### Answers

1. The document being processed.
2. No. It uses query middleware; save middleware does not run automatically.
3. Before calling `mongoose.model()` for that schema.

## Challenge: normalize a slug before save

Add a document `pre('validate')` hook that derives a lowercase dash-separated slug from a title. Explain why you should also ensure the slug is unique if URLs rely on it.

### Solution

```js
articleSchema.pre('validate', function() {
  if (this.title) {
    this.slug = this.title.trim().toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
  }
});
```

Add a suitable unique index and handle duplicate-key errors; a validator alone cannot guarantee uniqueness under concurrent writes.

## Key takeaways

- Match middleware type to the operation and know what `this` represents.
- Register hooks before compiling the model.
- Document save hooks and query update hooks are different.

## Further reading

- [Mongoose Middleware](https://mongoosejs.com/docs/middleware.html)
- [Mongoose Validation](https://mongoosejs.com/docs/validation.html)
