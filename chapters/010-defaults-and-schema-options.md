# Chapter 010: Defaults and Schema Options

## Learning goals

Apply defaults, trim/transform string values, enable timestamps, and understand schema-level options.

## 1. Defaults fill missing values

```js
const settingsSchema = new mongoose.Schema({
  theme: { type: String, default: 'light' },
  alertsEnabled: { type: Boolean, default: true },
  tags: { type: [String], default: [] },
  createdAt: { type: Date, default: Date.now }
});
```

A default usually applies when a value is `undefined`, not when it is explicitly `null`. Use a function when the default should be newly created per document, such as `Date.now` or `() => []` for mutable structures. Avoid sharing one object or array instance as a default.

## 2. Normalize string input

```js
const accountSchema = new mongoose.Schema({
  email: { type: String, trim: true, lowercase: true },
  nickname: { type: String, trim: true }
});
```

Schema setters such as `trim` and `lowercase` can normalize values as Mongoose handles them. Explicit normalization in an API/service layer can still be useful so validation and error messages are clear. Decide on one consistent policy and test it.

## 3. Timestamps

```js
const postSchema = new mongoose.Schema(
  { title: { type: String, required: true } },
  { timestamps: true }
);
```

Mongoose adds `createdAt` and `updatedAt` and maintains them for common document and query updates. You can customize timestamp field names when needed. Timestamps are application-managed fields; do not treat them as a trusted audit record if users can change data through another client.

## 4. Strict behavior and collection configuration

Schema options affect what Mongoose accepts or how it communicates with MongoDB:

```js
const schema = new mongoose.Schema(
  { title: String },
  { strict: true, collection: 'posts', timestamps: true }
);
```

`strict` controls undeclared paths in document construction and updates. An application may deliberately permit additional fields, but relaxed schemas can make typos persist as unexpected data. `collection` selects a particular collection. Check options against the Mongoose version and existing data before changing them.

## 5. Defaults do not replace validation

A default can provide a value when omitted, but you may still want to validate the result and reject explicitly invalid values. For example, a default role of `reader` should be paired with an enum so that an invalid role is not accepted.

## Exercises

1. Does `default: 'light'` usually replace an explicitly supplied `null`?
2. What are the standard timestamp fields?
3. Why can strict schema behavior help catch mistakes?

### Answers

1. No. Defaults generally apply when the path is `undefined`.
2. `createdAt` and `updatedAt`.
3. It can prevent undeclared or mistyped paths from silently becoming part of saved data.

## Challenge: user preferences

Create a schema with trimmed/lowercase email, `theme` default `light` with enum `light` or `dark`, `notifications` default true, and timestamps.

### Solution

```js
const preferenceSchema = new mongoose.Schema({
  email: { type: String, required: true, trim: true, lowercase: true },
  theme: { type: String, enum: ['light', 'dark'], default: 'light' },
  notifications: { type: Boolean, default: true }
}, { timestamps: true });
```

## Key takeaways

- Defaults fill omitted values; they are not substitutes for validation.
- Use setters and schema options intentionally and consistently.
- `timestamps` adds standard creation/update metadata.

## Further reading

- [Mongoose Schema Guide](https://mongoosejs.com/docs/guide.html)
- [Mongoose SchemaTypes](https://mongoosejs.com/docs/schematypes.html)
