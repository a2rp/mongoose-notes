# Chapter 009: Validation and Custom Validators

## Learning goals

Use built-in validators, write a custom validator, and handle validation errors without confusing validation with authorization.

## 1. Validation lives in the schema

```js
const memberSchema = new mongoose.Schema({
  name: { type: String, required: true, trim: true, minlength: 2, maxlength: 60 },
  age: { type: Number, min: 13, max: 120 },
  role: { type: String, enum: ['reader', 'author', 'moderator'], default: 'reader' }
});
```

Common built-ins include `required`; numbers support `min` and `max`; strings support `enum`, `match`, `minLength`, and `maxLength`. Validators help reject malformed data before persistence.

## 2. Validate explicitly or during save

```js
const member = new Member({ name: 'A', age: 10 });
try {
  await member.validate();
} catch (error) {
  console.log(error.name); // ValidationError
  console.log(error.errors.age?.message);
}
```

Mongoose runs validation as part of saving a document. You can also call `validate()` directly to report issues earlier. Validators generally do not run for `undefined` values unless the path is required.

## 3. Custom validators

Use a custom validator when a built-in rule is not enough:

```js
const schema = new mongoose.Schema({
  website: {
    type: String,
    validate: {
      validator(value) {
        return value == null || /^https:\/\//.test(value);
      },
      message: 'Website must use HTTPS'
    }
  }
});
```

A validator should be focused and predictable. Keep network calls and expensive operations out of validators; they run during data validation and may be invoked in several code paths.

## 4. Update validators are a separate case

Query update methods do not behave exactly like loading a document, changing it, and saving it. Enable update validation explicitly when appropriate:

```js
await Member.updateOne(
  { _id: id },
  { $set: { age: 10 } },
  { runValidators: true }
);
```

Update validators apply to updated paths and supported operators; they do not always have the same document context as save validators. Test the exact update operations your app uses. For rules involving several fields, load and validate a document or enforce the invariant in a dedicated service layer.

## 5. Format errors for users safely

A validation error can contain details about invalid paths. Convert it to a concise client-facing message; do not return stack traces or sensitive internal data.

```js
function validationMessages(error) {
  if (error.name !== 'ValidationError') return [];
  return Object.values(error.errors).map((item) => item.message);
}
```

Validation answers “does this data follow rules?” Authorization answers “is this caller allowed to do this?” You need both.

## Exercises

1. Which built-in option limits a numeric value to at least zero?
2. Do validators normally reject a missing optional path?
3. What option enables validators for supported query updates?

### Answers

1. `min: 0`.
2. No. A missing value is `undefined`; only `required` is the built-in validator that treats absence as a failure.
3. `{ runValidators: true }`.

## Challenge: validate a registration

Define required trimmed `name`, a lowercased email that must match a simple email pattern, and a `plan` enum of `free` or `team`. Add a custom validator that rejects a reserved demo address.

### Example solution

```js
const schema = new mongoose.Schema({
  name: { type: String, required: true, trim: true, minlength: 2 },
  email: {
    type: String,
    required: true,
    lowercase: true,
    match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
    validate: (value) => value !== 'blocked@example.com'
  },
  plan: { type: String, enum: ['free', 'team'], default: 'free' }
});
```

Email syntax checks are only basic formatting checks, not proof that a mailbox exists.

## Key takeaways

- Put reusable data-shape rules in schema validators.
- Test update validation separately from document `save()` validation.
- Keep validation and authorization distinct.

## Further reading

- [Mongoose Validation](https://mongoosejs.com/docs/validation.html)
