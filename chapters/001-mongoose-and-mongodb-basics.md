# Chapter 001: Mongoose and MongoDB Basics

## Learning goals

By the end of this chapter, you can explain what MongoDB stores, what Mongoose adds, and how a schema, model, and document fit together.

## 1. MongoDB stores documents

MongoDB is a database that stores records as BSON documents. BSON looks similar to JSON, but supports additional data types such as dates and ObjectIds. A `users` collection might contain:

```json
{
  "_id": "...",
  "name": "Mina Patel",
  "email": "mina@example.com",
  "active": true
}
```

A **database** groups collections. A **collection** groups related documents. A **document** is one record. In a relational database, you may compare a collection to a table and a document to a row, but MongoDB documents can contain nested objects and arrays.

## 2. What Mongoose does

Mongoose is an Object Data Modeling (ODM) library for Node.js. It gives JavaScript applications a structured way to describe document shapes, cast values, validate data, run hooks, and communicate with MongoDB. It does not replace MongoDB: MongoDB stores the data, while Mongoose helps your application work with it.

Imagine a library card form. The form defines which fields should exist and which values are acceptable. A Mongoose schema serves a similar purpose for application data.

## 3. The three core terms

- **Schema:** rules and configuration for a kind of document.
- **Model:** a constructor and database interface created from a schema.
- **Document:** one model instance representing one record.

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const bookSchema = new Schema({
  title: { type: String, required: true },
  pages: { type: Number, min: 1 },
  published: { type: Boolean, default: false }
});

const Book = mongoose.model('Book', bookSchema);
const book = new Book({ title: 'Small Steps', pages: 120 });

console.log(book.title); // Small Steps
console.log(book.published); // false, supplied by the default
```

At this point `book` is a document in your program. It is not stored until you save it or use a model method that writes to MongoDB. A model name such as `Book` is normally mapped by Mongoose to a plural, lowercase collection name such as `books`.

## 4. A first runnable project

Use Node.js and a MongoDB development database. Keep database credentials out of source code; this first example uses a local development URI.

```bash
mkdir mongoose-intro
cd mongoose-intro
npm init -y
npm install mongoose
```

Create `index.js`:

```js
const mongoose = require('mongoose');
const { Schema } = mongoose;

const noteSchema = new Schema({
  title: { type: String, required: true },
  text: { type: String, default: '' }
});
const Note = mongoose.model('Note', noteSchema);

async function main() {
  await mongoose.connect('mongodb://127.0.0.1:27017/mongoose_intro');
  const note = await Note.create({ title: 'First note', text: 'Hello MongoDB!' });
  console.log(note.title, note._id.toString());
  await mongoose.disconnect();
}

main().catch(async (error) => {
  console.error(error);
  await mongoose.disconnect();
  process.exitCode = 1;
});
```

Run `node index.js` while your local MongoDB server is running. If you use a hosted database, substitute a URI from your provider and load it from an environment variable. Never commit real credentials.

## Common beginner misunderstandings

1. **“The schema is the database.”** The schema is application-side configuration. MongoDB stores BSON documents.
2. **“Constructing a model instance saves it.”** It only creates an in-memory document; call `save()` or a model write method to persist it.
3. **“Mongoose makes every database operation safe automatically.”** You still need authorization, input handling, sensible query filters, and secure configuration.

## Exercises

1. In your own words, distinguish a database, collection, document, schema, model, and document instance.
2. What will `published` contain if it is omitted from the example `Book` creation?
3. Does `new Note({ title: 'Draft' })` write anything to MongoDB by itself?

### Answers

1. A database contains collections; collections contain documents. A schema describes expected document paths and behavior; a model is built from the schema and provides constructors/database operations; a document instance is one in-memory model object.
2. `false`, because the schema defines that default.
3. No. It is only in memory until saved or passed to a write operation.

## Challenge: model a recipe

Create a `Recipe` schema with a required string `name`, a numeric `servings` value with a minimum of 1, and a `vegetarian` boolean defaulting to `false`. Create one recipe document and print its name.

### Solution

```js
const recipeSchema = new Schema({
  name: { type: String, required: true },
  servings: { type: Number, min: 1 },
  vegetarian: { type: Boolean, default: false }
});
const Recipe = mongoose.model('Recipe', recipeSchema);
const dinner = new Recipe({ name: 'Lentil soup', servings: 4 });
console.log(dinner.name); // Lentil soup
```

To store it, use `await dinner.save()` after connecting to MongoDB.

## Key takeaways

- MongoDB stores BSON documents in collections grouped by databases.
- Mongoose is a Node.js ODM that adds schemas, models, casting, validation, and other application-side tools.
- Create a schema, compile a model from it, then create documents from the model.
- Writing to MongoDB requires an explicit persistence operation.

## Further reading

- [Mongoose Quick Start](https://mongoosejs.com/docs/index.html)
- [Mongoose Models](https://mongoosejs.com/docs/models.html)
- [MongoDB BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)
