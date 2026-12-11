# Chapter 024: Plugins and Reusable Schema Logic

## Learning goals

Package reusable schema behavior as a plugin and apply it before compiling models.

## 1. What a plugin is

A Mongoose plugin is a function that receives a schema and can add paths, methods, indexes, or middleware. It helps share consistent behavior across schemas without copy-pasting.

```js
function timestampsAuditPlugin(schema) {
  schema.add({ lastChangedBy: mongoose.Schema.Types.ObjectId });
  schema.index({ updatedAt: -1 });
}
```

A plugin should have a focused responsibility and documented options. Do not build a general framework when a small shared helper is enough.

## 2. Write an option-aware plugin

```js
function softDeletePlugin(schema, options = {}) {
  const field = options.field || 'deletedAt';
  schema.add({ [field]: { type: Date, default: null } });

  schema.methods.softDelete = function() {
    this[field] = new Date();
    return this.save();
  };
}
```

This adds a path and method, but it does not automatically change every query. If you add middleware to hide deleted records, provide a deliberate way for maintenance/admin operations to include them.

## 3. Apply before model compilation

```js
const schema = new mongoose.Schema({ title: String });
schema.plugin(softDeletePlugin, { field: 'removedAt' });
const Article = mongoose.model('Article', schema);
```

The schema should be fully configured before it is compiled into a model. Reuse the plugin rather than applying it multiple times unintentionally.

## 4. Test plugins independently

Test that a plugin adds its expected path/method/index and that the resulting model behavior is correct. A plugin that silently changes query filters can have broad effects, so include tests for normal users, admin queries, and edge cases.

## Exercises

1. What object does a schema plugin modify?
2. When should a plugin normally be applied?
3. Why can a hidden global soft-delete filter be surprising?

### Answers

1. The schema passed to it.
2. Before compiling the model.
3. It may hide data from administrative or cleanup operations and make query behavior implicit.

## Challenge: slug plugin

Write a plugin that adds a `slug` string and a document method to create a lowercase dash-separated slug from `title`. Apply it before model compilation.

### Solution

```js
function slugPlugin(schema) {
  schema.add({ slug: { type: String, index: true } });
  schema.methods.refreshSlug = function() {
    this.slug = (this.title || '').trim().toLowerCase()
      .replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
  };
}
articleSchema.plugin(slugPlugin);
const Article = mongoose.model('Article', articleSchema);
```

If slugs must be unique, create a unique index and handle duplicate-key errors.

## Key takeaways

- Plugins package focused reusable schema behavior.
- Apply plugins before model compilation.
- Test implicit middleware and query effects carefully.

## Further reading

- [Mongoose Plugins](https://mongoosejs.com/docs/plugins.html)
- [Mongoose Schemas](https://mongoosejs.com/docs/guide.html)
