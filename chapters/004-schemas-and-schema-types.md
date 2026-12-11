# Chapter 004: Schemas and Schema Types

## Learning goals

Define a schema, choose common SchemaTypes, configure paths, and understand casting and defaults.

## 1. A schema describes application data

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const productSchema = new Schema({
  name: String,
  price: Number,
  inStock: Boolean,
  tags: [String],
  releasedAt: Date
});
```

Each property describes a path and its SchemaType. Mongoose uses that information for casting, validation, defaults, getters/setters, and other behavior. A schema is not a rigid database-wide rule: other clients may write documents without going through this Mongoose schema, so validate at trusted boundaries and consider MongoDB collection validation where appropriate.

## 2. Common SchemaTypes

- `String`: names, labels, email addresses.
- `Number`: counts and ordinary numeric values.
- `Boolean`: true/false flags.
- `Date`: time values; use dates instead of ambiguous date strings.
- `Buffer`: binary data, though large files usually belong in dedicated object storage.
- `Schema.Types.ObjectId`: references or MongoDB document identifiers.
- `Array`: lists of values or subdocuments.
- `Map`: key/value data with a declared value type.
- `Mixed`: flexible values with fewer guarantees; use sparingly.

A schema path can use shorthand or an options object:

```js
const userSchema = new Schema({
  displayName: String,
  age: { type: Number, min: 0, max: 130 },
  role: { type: String, enum: ['reader', 'editor'], default: 'reader' },
  createdAt: { type: Date, default: Date.now }
});
```

For a date default, pass the function `Date.now`, not `Date.now()`. The function is called when a new document needs a value; calling it immediately would reuse one fixed timestamp.

## 3. Casting is convenient, but check inputs

Mongoose attempts to convert compatible values to the declared type. For example, a numeric string may cast to a number when constructing a document. If conversion fails, validation/save can reject with a `CastError`.

```js
const product = new Product({ name: 'Lamp', price: '19.95' });
console.log(product.price); // 19.95 as a number after casting
```

Do not treat casting as complete input validation. Parse and validate request data in your application, then rely on schema validation as another useful layer.

## 4. Schema options

Schemas accept options as the second argument:

```js
const eventSchema = new Schema(
  { title: { type: String, required: true } },
  { timestamps: true, strict: true }
);
```

`timestamps: true` adds and maintains `createdAt` and `updatedAt` for supported operations. `strict` controls how Mongoose treats paths not declared in the schema. Read the option documentation before changing defaults: strictness and timestamp behavior can affect existing data and updates.

## Exercises

1. Which type would you use for a list of tags?
2. Why is `default: Date.now` usually preferable to `default: Date.now()`?
3. Does Mongoose casting mean you can skip validating HTTP request input?

### Answers

1. An array of strings: `tags: [String]`.
2. The function is called separately when each document needs its default time; `Date.now()` computes one value immediately.
3. No. Casting helps convert values but is not a replacement for application-level validation and authorization.

## Challenge: product schema

Create a schema for a product with required `name`, non-negative `price`, an enum `status` of `draft`, `active`, or `archived`, a string tag array, and timestamps.

### Solution

```js
const productSchema = new Schema({
  name: { type: String, required: true, trim: true },
  price: { type: Number, min: 0, required: true },
  status: { type: String, enum: ['draft', 'active', 'archived'], default: 'draft' },
  tags: { type: [String], default: [] }
}, { timestamps: true });
```

## Key takeaways

- A schema gives Mongoose path types and behavior.
- SchemaType options can define defaults, validation, and transformations.
- Casting is useful but does not remove the need for input validation.

## Further reading

- [Mongoose Schemas](https://mongoosejs.com/docs/guide.html)
- [Mongoose SchemaTypes](https://mongoosejs.com/docs/schematypes.html)
