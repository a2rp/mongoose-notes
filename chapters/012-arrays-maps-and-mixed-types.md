# Chapter 012: Arrays, Maps, and Mixed Types

## Learning goals

Model arrays, maps, and flexible values, and understand the tradeoff between flexibility and validation.

## 1. Arrays

```js
const playlistSchema = new mongoose.Schema({
  name: { type: String, required: true },
  tags: { type: [String], default: [] },
  ratings: { type: [Number], default: [] }
});
```

Arrays are useful for bounded lists such as labels or a small set of ratings. Add validation or application limits so users cannot create an unbounded array that makes documents costly to read and update.

## 2. Arrays of subdocuments

```js
const taskSchema = new mongoose.Schema({
  title: { type: String, required: true },
  done: { type: Boolean, default: false }
});
const boardSchema = new mongoose.Schema({ tasks: { type: [taskSchema], default: [] } });
```

Mongoose tracks changes to document arrays. When updating nested array values through query operators, use a precise filter and consider `runValidators: true`.

## 3. Maps

Maps support dynamic keys with one consistent value type:

```js
const profileSchema = new mongoose.Schema({
  labels: { type: Map, of: String, default: {} }
});
const profile = new Profile({ labels: { locale: 'en', theme: 'dark' } });
console.log(profile.labels.get('theme'));
profile.labels.set('timezone', 'Asia/Kolkata');
```

A map is safer than an unrestricted mixed object when keys vary but values share a known type. Validate allowed keys at the application boundary if only certain names are acceptable.

## 4. Mixed values

`Schema.Types.Mixed` allows values of different shapes:

```js
const eventSchema = new mongoose.Schema({
  metadata: mongoose.Schema.Types.Mixed
});
```

This flexibility reduces schema guarantees. Mongoose may not detect deep changes inside a mixed value automatically. If you mutate a nested value in place, call `doc.markModified('metadata')` before saving. Prefer a typed nested schema or map when possible.

## 5. Keep document size and shape predictable

MongoDB documents have size limits and arrays can grow into performance problems. If a list can grow indefinitely, store entries in their own collection and query them with a parent identifier instead of endlessly appending to one document.

## Exercises

1. When is a map more constrained than a Mixed path?
2. What may be needed after mutating a nested Mixed object?
3. What is a risk of an unbounded array?

### Answers

1. A map declares a value type for its dynamic keys.
2. Call `markModified()` for the changed Mixed path before saving.
3. It can create large documents and expensive reads/updates.

## Challenge: localized labels

Create a schema with a `labels` map whose values are strings and a `keywords` string array. Add a function that stores a locale label and reads it back.

### Solution

```js
const schema = new mongoose.Schema({
  labels: { type: Map, of: String, default: {} },
  keywords: { type: [String], default: [] }
});
const Settings = mongoose.model('Settings', schema);
const settings = new Settings();
settings.labels.set('en', 'English');
console.log(settings.labels.get('en'));
```

## Key takeaways

- Arrays represent lists; maps represent variable keys with typed values.
- Mixed types trade away automatic structure and change tracking.
- Reconsider arrays that can grow without a bound.

## Further reading

- [Mongoose SchemaTypes](https://mongoosejs.com/docs/schematypes.html)
- [Mongoose Subdocuments](https://mongoosejs.com/docs/subdocs.html)
