# Mongoose Notes

A beginner-friendly, hands-on course for learning Mongoose with Node.js and MongoDB. It starts with the schema/model/document basics and progresses through queries, validation, relationships, middleware, performance, transactions, security, deployment, and a complete API capstone.

Every chapter contains explanations, runnable or adaptable examples, exercises with answers, and a challenge with a solution. Examples use modern Mongoose APIs; always check the documentation matching the version installed in your project.

## Who this course is for

This course is for learners who know basic JavaScript and want to use MongoDB from Node.js. Prior database experience is helpful but not required. The first chapters introduce core database vocabulary and setup.

## Before you begin

- Install a supported Node.js version and npm.
- Have access to a local MongoDB instance or a development database.
- Create a project and install Mongoose with `npm install mongoose`.
- Keep connection URIs and credentials in environment variables. Never commit secrets.

## How to study

1. Start with Chapter 001 and work through the chapters in order.
2. Type the examples into a small project instead of only reading them.
3. Attempt each exercise before checking its answer, then complete the challenge.
4. Use a separate development/test database; do not run practice cleanup against production.
5. Add runtime validation and authorization to application inputs. Mongoose schemas do not replace either.
6. Check the official docs for the exact Mongoose and MongoDB versions you use.

## Chapters

- [Chapter 001: Chapter 001: Mongoose and MongoDB Basics](chapters/001-mongoose-and-mongodb-basics.md)
- [Chapter 002: Chapter 002: Installation and Project Setup](chapters/002-installation-and-project-setup.md)
- [Chapter 003: Chapter 003: Connect to MongoDB](chapters/003-connect-to-mongodb.md)
- [Chapter 004: Chapter 004: Schemas and Schema Types](chapters/004-schemas-and-schema-types.md)
- [Chapter 005: Chapter 005: Models and Collections](chapters/005-models-and-collections.md)
- [Chapter 006: Chapter 006: Create, Read, Update, and Delete](chapters/006-create-read-update-delete.md)
- [Chapter 007: Chapter 007: Querying and Filters](chapters/007-querying-and-filters.md)
- [Chapter 008: Chapter 008: Query Options, Sorting, and Pagination](chapters/008-query-options-sorting-and-pagination.md)
- [Chapter 009: Chapter 009: Validation and Custom Validators](chapters/009-validation-and-custom-validators.md)
- [Chapter 010: Chapter 010: Defaults and Schema Options](chapters/010-defaults-and-schema-options.md)
- [Chapter 011: Chapter 011: Subdocuments and Nested Data](chapters/011-subdocuments-and-nested-data.md)
- [Chapter 012: Chapter 012: Arrays, Maps, and Mixed Types](chapters/012-arrays-maps-and-mixed-types.md)
- [Chapter 013: Chapter 013: References and Populate](chapters/013-references-and-populate.md)
- [Chapter 014: Chapter 014: Virtuals and Derived Values](chapters/014-virtuals-and-derived-values.md)
- [Chapter 015: Chapter 015: Middleware and Hooks](chapters/015-middleware-hooks.md)
- [Chapter 016: Chapter 016: Instance and Static Methods](chapters/016-instance-and-static-methods.md)
- [Chapter 017: Chapter 017: Indexes and Unique Constraints](chapters/017-indexes-and-unique-constraints.md)
- [Chapter 018: Chapter 018: Aggregation Pipelines](chapters/018-aggregation-pipelines.md)
- [Chapter 019: Chapter 019: Lean Queries and Performance](chapters/019-lean-queries-and-performance.md)
- [Chapter 020: Chapter 020: Transactions and Sessions](chapters/020-transactions-and-sessions.md)
- [Chapter 021: Chapter 021: Errors and Duplicate Key Handling](chapters/021-errors-and-duplicate-key-handling.md)
- [Chapter 022: Chapter 022: Timestamps, Versioning, and Concurrency](chapters/022-timestamps-versioning-and-concurrency.md)
- [Chapter 023: Chapter 023: Discriminators and Model Inheritance](chapters/023-discriminators-and-model-inheritance.md)
- [Chapter 024: Chapter 024: Plugins and Reusable Schema Logic](chapters/024-plugins-and-reusable-schema-logic.md)
- [Chapter 025: Chapter 025: Express API Integration](chapters/025-express-api-integration.md)
- [Chapter 026: Chapter 026: TypeScript with Mongoose](chapters/026-typescript-with-mongoose.md)
- [Chapter 027: Chapter 027: Testing Mongoose Applications](chapters/027-testing-mongoose-applications.md)
- [Chapter 028: Chapter 028: Security and Safe Data Handling](chapters/028-security-and-safe-data-handling.md)
- [Chapter 029: Chapter 029: Connection Pooling and Reliability](chapters/029-connection-pooling-and-reliability.md)
- [Chapter 030: Chapter 030: Data Modeling and Schema Design](chapters/030-data-modeling-and-schema-design.md)
- [Chapter 031: Chapter 031: Migrations and Data Changes](chapters/031-migrations-and-data-changes.md)
- [Chapter 032: Chapter 032: Debugging and Observability](chapters/032-debugging-and-observability.md)
- [Chapter 033: Chapter 033: Deployment and Environment Configuration](chapters/033-deployment-and-environment-configuration.md)
- [Chapter 034: Chapter 034: Capstone Project — Build a Notes API](chapters/034-capstone-project.md)
- [Chapter 035: Chapter 035: Glossary and Further Learning](chapters/035-glossary-and-further-learning.md)

## Course map

- Chapters 001–008: MongoDB/Mongoose foundations, setup, schemas, models, CRUD, queries, and pagination.
- Chapters 009–016: validation, defaults, nested data, arrays/maps, references, virtuals, middleware, and methods.
- Chapters 017–024: indexes, aggregation, performance, transactions, errors, concurrency, discriminators, and plugins.
- Chapters 025–033: Express, TypeScript, testing, security, connection reliability, data modeling, migrations, debugging, and deployment.
- Chapter 034: build a notes API capstone.
- Chapter 035: glossary and continued learning.

## License

These notes are available under the MIT License. See [LICENSE](LICENSE).

## Official references

- [Mongoose Guides](https://mongoosejs.com/docs/guides.html)
- [Mongoose API](https://mongoosejs.com/docs/api/mongoose.html)
- [MongoDB Manual](https://www.mongodb.com/docs/manual/)
