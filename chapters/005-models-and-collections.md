# Chapter 005: Models and Collections

## Learning goals

Compile a model from a schema, understand the model-to-collection mapping, and create and inspect documents.

## 1. Compile the model after configuring the schema

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const movieSchema = new Schema({
  title: { type: String, required: true },
  year: Number
});

const Movie = mongoose.model('Movie', movieSchema);
```

A model is a class-like object that creates documents and provides methods such as `find()`, `create()`, and `deleteOne()`. A model instance is a document. The model is associated with a collection. By default, Mongoose derives a lowercase plural collection name from the model name, so `Movie` commonly maps to `movies`.

You can specify the collection name when defining the schema:

```js
const legacySchema = new Schema({ title: String }, { collection: 'film_archive' });
const Film = mongoose.model('Film', legacySchema);
```

Use an explicit collection name when connecting to an existing collection or when your naming convention requires it.

## 2. A model belongs to a connection

The common `mongoose.model()` API uses Mongoose's default connection. If an application uses a separate connection, compile the model from that connection:

```js
const connection = await mongoose.createConnection(uri).asPromise();
const AuditEvent = connection.model('AuditEvent', auditSchema);
```

Avoid compiling duplicate models with the same name on the same connection during hot reloads or test setup. Model registration is connection-specific.

## 3. Create documents

```js
const movie = new Movie({ title: 'The Quiet Planet', year: 2024 });
console.log(movie.title); // in-memory value
await movie.save();       // persists it

const another = await Movie.create({ title: 'Morning Sky', year: 2023 });
```

`create()` saves the new document and returns it. A model constructor alone does not write to the database. Documents expose Mongoose methods such as `save()`, `validate()`, and `toObject()`.

## 4. Inspect a document

```js
const found = await Movie.findOne({ title: 'The Quiet Planet' });
if (found) {
  console.log(found._id.toString());
  console.log(found.toObject());
}
```

Documents include an `_id` by default. `toObject()` gives you a plain JavaScript object representation, which can be useful when serializing or inspecting data. Be mindful of what fields you expose in an API response.

## 5. Naming and model reuse

Choose clear singular model names (`User`, `Order`, `BlogPost`) and keep them consistent. Mongoose's default collection naming is convenient, but applications that inherit a legacy database should verify the actual collection name instead of guessing.

## Exercises

1. What is the difference between a model and a document?
2. If a model is named `Category`, what default collection name should you expect?
3. Does `new Movie({ title: 'A' })` persist automatically?

### Answers

1. The model is the compiled constructor/database API; a document is one instance representing a record.
2. Typically `categories`, because Mongoose lowercases and pluralizes the model name.
3. No. Call `save()` or use a saving model method such as `create()`.

## Challenge: model a library book

Create `Book` from a schema with required `title`, optional `author`, and `publishedYear`. Specify collection name `library_books`, create one book, and save it.

### Solution

```js
const bookSchema = new Schema({
  title: { type: String, required: true },
  author: String,
  publishedYear: Number
}, { collection: 'library_books' });
const Book = mongoose.model('Book', bookSchema);
const book = new Book({ title: 'A Friendly Database', author: 'R. Example', publishedYear: 2025 });
await book.save();
```

## Key takeaways

- Models are compiled from schemas and provide document constructors plus database operations.
- Documents represent individual records and need a write operation to persist.
- Default collection naming is helpful, but explicit collection configuration matters for legacy data.

## Further reading

- [Mongoose Models](https://mongoosejs.com/docs/models.html)
- [Mongoose Connections](https://mongoosejs.com/docs/connections.html)
