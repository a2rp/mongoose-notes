# Chapter 035: Glossary and Further Learning

## Glossary

- **Aggregation:** A MongoDB pipeline that filters, groups, joins, or reshapes records.
- **BSON:** MongoDB's binary document format, similar to JSON with additional types.
- **Casting:** Converting a value to the type declared by a Mongoose schema path.
- **Collection:** A group of MongoDB documents, comparable to a table for a rough analogy.
- **Connection:** A Mongoose/MongoDB driver link used by models to communicate with a database.
- **Document:** One BSON record in MongoDB; in Mongoose, a hydrated instance of a model.
- **ODM:** Object Data Modeling library; maps application objects to document database operations.
- **Hydrated document:** A Mongoose document instance with change tracking and methods.
- **Index:** A MongoDB data structure that can speed selected query and sort patterns.
- **Middleware/hook:** Code that runs before or after supported Mongoose operations.
- **Model:** A schema-based constructor and API for creating, querying, updating, and deleting documents.
- **ObjectId:** A commonly used MongoDB identifier type.
- **Populate:** Mongoose feature that fetches referenced documents and replaces reference IDs in results.
- **Schema:** Mongoose definition of paths, types, validators, indexes, methods, and options.
- **SchemaType:** The Mongoose type/configuration for one schema path, such as `String` or `Number`.
- **Session:** A MongoDB context used for operations such as transactions.
- **Subdocument:** A nested document governed by a child schema.
- **Transaction:** A group of database operations committed or rolled back together.
- **Validation:** Checking whether data follows defined constraints.
- **Virtual:** A computed Mongoose property that is not stored as a regular database path.

## A practical learning path

1. Rebuild the examples from Chapters 001–008 without copying, then explain each query in your own words.
2. Add validation and error mapping from Chapters 009 and 021.
3. Model a small domain using embedded data and references; write down the access patterns first.
4. Add indexes only after identifying the queries they should support.
5. Build the Notes API capstone and test ownership, validation, and pagination.
6. Read the migration guide when upgrading Mongoose and check the docs for the exact version your project uses.

## Suggested practice projects

- Recipe collection with tags and ingredients.
- Library API with books, authors, and availability history.
- Habit tracker with bounded daily summaries and separate event history.
- Issue tracker with comments and status changes.
- Personal notes service using the capstone checklist.

For each project, include a README, environment example without secrets, input validation, indexes based on queries, tests, and a documented data model.

## Self-assessment

You are ready to build a small Mongoose-backed feature when you can:

- Explain the difference between a schema, model, document, and collection.
- Connect once and safely manage configuration.
- Validate input and handle expected errors.
- Choose embedding or references based on use cases.
- Use indexes, pagination, and projections thoughtfully.
- Scope database operations to authorized users.
- Test using isolated data and plan schema changes as migrations.

## Answers to reflection questions

1. **Why is a model not the same as a collection?** A model is application code compiled from a schema; the collection is the database storage it targets.
2. **Why does `populate()` not guarantee referential integrity?** It reads references but MongoDB does not automatically require each referenced ID to exist.
3. **Why is a unique index needed for uniqueness?** Concurrent requests can race; the database index enforces uniqueness at write time.
4. **Why use `lean()` selectively?** It returns simpler objects but removes hydrated document behaviors.

## Official documentation

- [Mongoose Guides](https://mongoosejs.com/docs/guides.html)
- [Mongoose API](https://mongoosejs.com/docs/api/mongoose.html)
- [Mongoose Migration Guides](https://mongoosejs.com/docs/migrating_to_9.html)
- [MongoDB Manual](https://www.mongodb.com/docs/manual/)
- [MongoDB Node.js Driver](https://www.mongodb.com/docs/drivers/node/current/)

Check documentation for the version pinned by your application; APIs and defaults can change between major releases.

## Exercises

1. Explain the difference between a schema and a model.
2. Which Mongoose feature loads documents referenced by ObjectId paths?
3. Why should you use a dedicated test database?

### Answers

1. A schema describes paths, types, and behavior; a model is compiled from the schema and provides constructors and database operations.
2. `populate()`.
3. Tests may create, change, or delete data, so isolating them protects real records and makes results reproducible.

## Challenge: explain your data model

Choose a small app such as a recipe book. Write a short plan naming two collections, one embedded field, one reference, and one query that should have an index. Explain why each choice fits the app's access patterns.

### Solution example

For a recipe app, store each recipe in `recipes` with an embedded bounded ingredient list because ingredients are normally read with the recipe. Reference the recipe's creator with an ObjectId because a user owns many recipes and has an independent profile lifecycle. Add an index such as `{ creatorId: 1, createdAt: -1 }` to support a creator's recent recipe list. Verify the index with realistic queries before production.
