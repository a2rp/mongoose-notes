# Chapter 016: Instance and Static Methods

## Learning goals

Add document instance methods and model static methods, while keeping persistence and business logic explicit.

## 1. Instance methods belong to documents

An instance method is useful when an operation naturally uses one document:

```js
const accountSchema = new mongoose.Schema({
  name: String,
  balance: { type: Number, min: 0, default: 0 }
});

accountSchema.methods.describe = function() {
  return `${this.name}: ${this.balance}`;
};
```

```js
const account = new Account({ name: 'Travel', balance: 100 });
console.log(account.describe());
```

Use a regular function so `this` is the document. A method should not surprise callers by performing a network write unless its name and documentation make that behavior clear.

## 2. Static methods belong to the model

A static method is appropriate for a query or operation over the collection:

```js
accountSchema.statics.findWithMinimumBalance = function(minimum) {
  return this.find({ balance: { $gte: minimum } }).sort({ name: 1 });
};

const accounts = await Account.findWithMinimumBalance(50);
```

Inside a static, `this` is the model. Return the query or its promise so the caller can await and handle failures.

## 3. Query helpers

For reusable query-chain behavior, schemas can define query helpers:

```js
accountSchema.query.active = function() {
  return this.where({ archived: false });
};
const activeAccounts = await Account.find().active();
```

Use a query helper when the behavior extends a chainable query. Keep names obvious and avoid magic global filtering that callers cannot discover.

## 4. Methods versus service functions

Schema methods are convenient for model-specific behavior. Application services can be a better home for workflows that coordinate multiple models, authorization, or external systems. Keep those boundaries explicit so the data layer does not silently depend on HTTP request state.

## Exercises

1. Should a method that formats one account usually be an instance method or static?
2. What does `this` mean in a model static?
3. Where might a workflow spanning orders and payments belong?

### Answers

1. Instance method.
2. The model constructor/API.
3. Usually an application service, where coordination and error handling are explicit.

## Challenge: published posts

Add a static `findPublished()` that returns published posts newest first, and an instance method `readingTime()` that estimates minutes at 200 words per minute from a `wordCount` field.

### Solution

```js
postSchema.statics.findPublished = function() {
  return this.find({ published: true }).sort({ createdAt: -1, _id: -1 });
};
postSchema.methods.readingTime = function() {
  return Math.max(1, Math.ceil((this.wordCount || 0) / 200));
};
```

## Key takeaways

- Instance methods use document data; statics use model-level behavior.
- Query helpers extend query chains.
- Keep multi-model workflows and request-specific decisions explicit in services.

## Further reading

- [Mongoose Schemas: methods, statics, and query helpers](https://mongoosejs.com/docs/guide.html)
