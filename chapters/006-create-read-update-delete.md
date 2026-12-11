# Chapter 006: Create, Read, Update, and Delete

## Learning goals

Perform the four basic data operations with model methods and choose methods based on whether you need the affected document returned.

## 1. Create

```js
const task = await Task.create({ title: 'Read the guide', done: false });
// Equivalent pattern:
const draft = new Task({ title: 'Write notes' });
await draft.save();
```

`create()` validates and saves a document. For a batch, `insertMany()` can be more efficient, but its validation and middleware behavior differs from creating and saving each document; check the API docs before relying on hooks.

## 2. Read

```js
const allOpen = await Task.find({ done: false });
const one = await Task.findOne({ title: 'Read the guide' });
const byId = await Task.findById(taskId);
```

`find()` returns an array (which may be empty). `findOne()` returns one matching document or `null`. `findById()` is a convenient lookup by `_id`. Always handle the possibility that a requested record does not exist.

## 3. Update

For document-aware changes, load, modify, and save:

```js
const task = await Task.findById(taskId);
if (!task) throw new Error('Task not found');
task.done = true;
await task.save();
```

For a direct atomic update, use a model update method:

```js
const result = await Task.updateOne(
  { _id: taskId },
  { $set: { done: true } },
  { runValidators: true }
);
console.log(result.matchedCount, result.modifiedCount);
```

Update validators are not enabled by default for all update operations. Set `runValidators: true` when you want schema validators to run on supported updated paths. They apply differently than full document validation, so test important rules.

If you need the updated document returned, use `findOneAndUpdate()` with `returnDocument: 'after'`:

```js
const updated = await Task.findByIdAndUpdate(
  taskId,
  { $set: { done: true } },
  { new: true, runValidators: true }
);
```

`new: true` is supported and widely used; check the current API option names for your installed release.

## 4. Delete

```js
const result = await Task.deleteOne({ _id: taskId });
if (result.deletedCount === 0) console.log('No matching task');
```

`deleteMany()` removes every matching record. Be careful: an empty filter `{}` can match the entire collection. For user-facing APIs, authorize the caller and use a suitably scoped filter.

## 5. Put operations behind functions

```js
async function completeTask(id) {
  const task = await Task.findById(id);
  if (!task) return null;
  task.done = true;
  await task.save();
  return task;
}
```

A small function makes missing-record behavior explicit and easier to test.

## Exercises

1. Which read method can return `null` when no match exists?
2. Why should a destructive `deleteMany()` filter be reviewed carefully?
3. When might you load a document, edit it, and call `save()` instead of using `updateOne()`?

### Answers

1. `findOne()` and `findById()` return a document or `null`.
2. A broad filter such as `{}` may delete all records.
3. When you need document behavior, full validation, or to run save middleware for changes.

## Challenge: build a small task service

Write `createTask(title)`, `listOpenTasks()`, and `completeTask(id)`. Reject a blank title, return an empty array when no tasks are open, and return `null` for an unknown ID.

### Example solution

```js
async function createTask(title) {
  if (typeof title !== 'string' || !title.trim()) throw new Error('Title is required');
  return Task.create({ title: title.trim(), done: false });
}
async function listOpenTasks() {
  return Task.find({ done: false }).sort({ createdAt: -1 });
}
async function completeTask(id) {
  const task = await Task.findById(id);
  if (!task) return null;
  task.done = true;
  return task.save();
}
```

## Key takeaways

- `create`, `find`, updates, and deletes are the core CRUD operations.
- Check `null` and result counts instead of assuming a match.
- Choose document `save()` or an atomic update intentionally; their middleware/validation behavior differs.

## Further reading

- [Mongoose Models](https://mongoosejs.com/docs/models.html)
- [Mongoose findOneAndUpdate](https://mongoosejs.com/docs/tutorials/findoneandupdate.html)
