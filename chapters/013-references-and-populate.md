# Chapter 013: References and Populate

## Learning goals

Store references between collections, populate selected related data, and avoid confusing population with a relational join.

## 1. Store an ObjectId reference

```js
const authorSchema = new mongoose.Schema({ name: String });
const storySchema = new mongoose.Schema({
  title: { type: String, required: true },
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'Author' }
});
const Author = mongoose.model('Author', authorSchema);
const Story = mongoose.model('Story', storySchema);
```

The `ref` names the model Mongoose should use when population is requested. Store the referenced document's ObjectId, not a copy of its entire record.

## 2. Populate when the feature needs related data

```js
const story = await Story.findById(storyId)
  .populate('author', 'name')
  .exec();

if (story) console.log(story.author?.name);
```

Population replaces the stored ID in the returned Mongoose result with the matching document. A missing reference may become `null`; for arrays, unmatched entries are omitted. Population is a convenience that performs additional database work. It is not the same mechanism as MongoDB's aggregation `$lookup`.

## 3. Populate multiple levels or arrays

```js
const stories = await Story.find({ published: true })
  .populate({ path: 'author', select: 'name avatar' })
  .exec();
```

Use `select` to return only fields needed by the feature. Nested population is possible, but excessive deep population can cause extra queries and large responses. Consider the data access pattern and whether aggregation or a different schema design would be clearer.

## 4. Filtering populated documents

A normal query filter such as `{ 'author.name': 'Mina' }` does not automatically filter by the referenced collection's fields. Population's `match` option filters the populated result, but it does not remove the parent document from the original query result. If you need parent filtering based on a related collection, consider aggregation with `$lookup` or query the related collection first.

```js
const stories = await Story.find().populate({
  path: 'author',
  match: { active: true },
  select: 'name active'
});
```

A story may remain in the result with `author: null` if its author does not match.

## 5. Reference or embed?

References work well when records are shared or have an independent lifecycle. Embedding is often simpler for bounded data read with its parent. A reference alone does not enforce relational integrity: your application decides what happens if the related record is deleted.

## Exercises

1. What does `ref: 'Author'` identify?
2. Does `populate({ match: ... })` necessarily remove unmatched parent stories?
3. Name a reason to embed instead of reference.

### Answers

1. The Mongoose model name used to populate the stored ObjectId.
2. No. The parent result may remain with its populated field set to `null`.
3. The data is bounded, belongs to the parent, and is commonly read with it.

## Challenge: comments with authors

Create a `Comment` schema with `text` and an `author` reference to `User`. Query comments for one post, populate only the author's `displayName`, and handle deleted/missing authors.

### Solution

```js
const commentSchema = new mongoose.Schema({
  post: { type: mongoose.Schema.Types.ObjectId, ref: 'Post', required: true },
  text: { type: String, required: true },
  author: { type: mongoose.Schema.Types.ObjectId, ref: 'User' }
});
const comments = await Comment.find({ post: postId })
  .populate('author', 'displayName')
  .exec();
for (const comment of comments) {
  console.log(comment.author?.displayName ?? 'Former member');
}
```

## Key takeaways

- Store ObjectId values with a model `ref` for relationships.
- `populate()` loads referenced documents on demand.
- Population adds database work and does not provide automatic referential integrity.

## Further reading

- [Mongoose Populate](https://mongoosejs.com/docs/populate.html)
- [MongoDB `$lookup`](https://www.mongodb.com/docs/manual/reference/operator/aggregation/lookup/)
