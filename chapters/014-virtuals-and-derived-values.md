# Chapter 014: Virtuals and Derived Values

## Learning goals

Create virtual properties that are computed from document data and understand when they are or are not stored.

## 1. A virtual is not a database path

A virtual is a property calculated by Mongoose and not persisted as a normal field:

```js
const personSchema = new mongoose.Schema({
  firstName: String,
  lastName: String
});

personSchema.virtual('fullName').get(function() {
  return [this.firstName, this.lastName].filter(Boolean).join(' ');
});

const Person = mongoose.model('Person', personSchema);
const person = new Person({ firstName: 'Mina', lastName: 'Patel' });
console.log(person.fullName); // Mina Patel
```

Use a regular function when accessing the document through `this`; an arrow function does not have its own `this` binding.

## 2. Virtual setters

A setter can split a computed input into real schema paths:

```js
personSchema.virtual('fullName').set(function(value) {
  const [firstName = '', ...rest] = value.trim().split(/\s+/);
  this.firstName = firstName;
  this.lastName = rest.join(' ');
});
```

This can make convenient application code, but keep normalization rules easy to understand. Virtual setters run on document instances; they are not a general replacement for request validation.

## 3. Include virtuals in serialized output

Virtuals are not included in JSON/object output by default unless configured:

```js
const personSchema = new mongoose.Schema(
  { firstName: String, lastName: String },
  { toJSON: { virtuals: true }, toObject: { virtuals: true } }
);
```

Alternatively, include them in a response mapper. Explicit response mapping is often safer for APIs because it lets you choose exactly which data is exposed.

## 4. Virtual populate

Virtuals can also describe a relationship in the opposite direction without storing a growing array of IDs on the parent:

```js
authorSchema.virtual('stories', {
  ref: 'Story',
  localField: '_id',
  foreignField: 'author'
});
```

Then populate it when needed:

```js
const author = await Author.findById(authorId).populate('stories');
```

Virtual populate is still a query. Avoid using it automatically for every list response if it leads to many large loads.

## Exercises

1. Is a normal virtual field stored in MongoDB?
2. Why does a virtual getter commonly use `function()` instead of an arrow function?
3. How can a virtual appear in `toJSON()` output?

### Answers

1. No. It is computed from other fields when accessed.
2. Mongoose binds the document as `this`; arrow functions capture `this` from their surrounding scope.
3. Configure `toJSON: { virtuals: true }` or map the response explicitly.

## Challenge: full name

Create a schema with `firstName` and `lastName`, add a `fullName` getter and setter, and verify setting `fullName = 'Ada Lovelace'` updates the two stored paths.

### Solution

```js
const schema = new mongoose.Schema({ firstName: String, lastName: String });
schema.virtual('fullName')
  .get(function() { return `${this.firstName} ${this.lastName}`.trim(); })
  .set(function(value) {
    const parts = value.trim().split(/\s+/);
    this.firstName = parts.shift() || '';
    this.lastName = parts.join(' ');
  });
const person = new Person({});
person.fullName = 'Ada Lovelace';
console.log(person.firstName, person.lastName);
```

## Key takeaways

- Virtual properties are computed and not stored as normal database paths.
- Virtuals can provide getters, setters, and reverse population.
- Choose serialization behavior deliberately, especially for API responses.

## Further reading

- [Mongoose Virtuals](https://mongoosejs.com/docs/tutorials/virtuals.html)
- [Mongoose Populate](https://mongoosejs.com/docs/populate.html)
