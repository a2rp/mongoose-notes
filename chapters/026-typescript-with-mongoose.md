# Chapter 026: TypeScript with Mongoose

## Learning goals

Create a typed schema and model, understand inferred document types, and distinguish stored data from hydrated document behavior.

## 1. Install TypeScript tooling

In an existing Node project, install Mongoose and TypeScript tooling appropriate to your build setup. Current Mongoose releases include TypeScript definitions. Avoid adding outdated community type packages unless your installed version explicitly requires them.

## 2. Let Mongoose infer types when possible

```ts
import { Schema, model } from 'mongoose';

const bookSchema = new Schema({
  title: { type: String, required: true },
  author: String,
  pages: { type: Number, min: 1 }
});

const Book = model('Book', bookSchema);
const book = new Book({ title: 'Typed Notes', pages: 90 });
console.log(book.title);
```

Mongoose can infer document types from schema definitions. Keeping the schema as a stable object and configuring it before model compilation helps inference stay accurate.

## 3. Provide a raw document interface when needed

```ts
import { Schema, model, Types } from 'mongoose';

interface IBook {
  title: string;
  author?: string;
  owner: Types.ObjectId;
}

const bookSchema = new Schema<IBook>({
  title: { type: String, required: true },
  author: String,
  owner: { type: Schema.Types.ObjectId, required: true, ref: 'User' }
});
const Book = model<IBook>('Book', bookSchema);
```

Use `Types.ObjectId` in a TypeScript interface for a value and `Schema.Types.ObjectId` in the schema definition. Keep the interface aligned with the schema; TypeScript does not automatically prove every validator option matches your interface.

## 4. Raw object versus hydrated document

A raw interface describes data shape. A hydrated document also has Mongoose behavior such as `.save()` and change tracking. Query results using `.lean()` are plain objects and should be typed/handled accordingly. Avoid making a raw interface extend `Document` unless a specific advanced pattern calls for it; it can interfere with Mongoose's type inference.

## 5. Type request input separately

A database document type is not automatically a safe HTTP request type. Define a separate request shape, validate it at runtime, and only then construct/update a model. TypeScript types disappear at runtime, so they do not validate incoming JSON.

## Exercises

1. Which type belongs in an interface for an ObjectId value: `Types.ObjectId` or `Schema.Types.ObjectId`?
2. Does TypeScript validate user JSON at runtime?
3. What extra behavior does a hydrated document have over a plain object?

### Answers

1. `Types.ObjectId`.
2. No. Runtime validation is still required.
3. Mongoose methods, change tracking, and document lifecycle behavior.

## Challenge: typed note model

Define an `INote` type with required `title` and optional `body`, build a schema/model, and create a note. Add a runtime validator for incoming title data separately.

### Solution

```ts
interface INote { title: string; body?: string }
const noteSchema = new Schema<INote>({
  title: { type: String, required: true },
  body: String
});
const Note = model<INote>('Note', noteSchema);
function validTitle(value: unknown): value is string {
  return typeof value === 'string' && value.trim().length > 0;
}
```

## Key takeaways

- Mongoose ships TypeScript support and can infer many schema types.
- Distinguish raw document types, hydrated documents, and lean objects.
- TypeScript annotations do not replace runtime input validation.

## Further reading

- [Mongoose TypeScript Support](https://mongoosejs.com/docs/typescript.html)
- [Mongoose Schemas](https://mongoosejs.com/docs/guide.html)
