# Chapter 011: Subdocuments and Nested Data

## Learning goals

Represent related values as nested objects or subdocuments and understand when embedded data is a good fit.

## 1. Plain nested objects

A nested object is useful when fields form one value and are usually read or written with the parent:

```js
const customerSchema = new mongoose.Schema({
  name: { type: String, required: true },
  address: {
    city: String,
    country: String
  }
});
```

You can access `customer.address.city`. For complex nested validation, define a child schema explicitly.

## 2. Single nested subdocuments

```js
const addressSchema = new mongoose.Schema({
  city: { type: String, required: true },
  country: { type: String, required: true }
}, { _id: false });

const customerSchema = new mongoose.Schema({
  name: { type: String, required: true },
  address: { type: addressSchema, required: true }
});
```

A subdocument has schema behavior such as validation and middleware. By default, subdocuments can have their own `_id`; use `_id: false` when a nested value does not need an independent identity.

## 3. Arrays of subdocuments

```js
const lineItemSchema = new mongoose.Schema({
  productName: { type: String, required: true },
  quantity: { type: Number, min: 1, required: true }
});

const orderSchema = new mongoose.Schema({
  items: { type: [lineItemSchema], default: [] }
});
```

An order can store its line items together, making a common “load order and its items” read convenient. Arrays of subdocuments have document helpers, and each item may have an `_id` useful for targeted changes.

## 4. Embedded or referenced?

Embed data when it belongs to the parent, is bounded in size, and is commonly used together. Reference another collection when the related data has an independent lifecycle, is shared by many parents, or could grow without a reasonable bound. This is a data-modeling decision; there is no single rule for all applications.

## 5. Update nested values carefully

```js
await Order.updateOne(
  { _id: orderId, 'items._id': itemId },
  { $set: { 'items.$.quantity': 3 } },
  { runValidators: true }
);
```

The positional `$` operator updates the matched array element. Include the element condition in the filter and verify the result. For rich business rules, loading the document, editing the subdocument, and saving can be clearer.

## Exercises

1. Name one reason to embed bounded line items in an order.
2. When might a reference be better than embedding?
3. What does `_id: false` do for a child schema?

### Answers

1. They are usually read with the order and belong to that order snapshot.
2. When the related entity is shared, independently managed, or can grow very large.
3. It disables automatic `_id` fields for those subdocuments.

## Challenge: shopping basket

Model a basket with required `ownerId` and an array of items. Each item needs a required product name, positive quantity, and non-negative unit price. Include a short code example that adds one item.

### Solution

```js
const itemSchema = new mongoose.Schema({
  productName: { type: String, required: true },
  quantity: { type: Number, required: true, min: 1 },
  unitPrice: { type: Number, required: true, min: 0 }
});
const basketSchema = new mongoose.Schema({
  ownerId: { type: mongoose.Schema.Types.ObjectId, required: true },
  items: { type: [itemSchema], default: [] }
});
const Basket = mongoose.model('Basket', basketSchema);
const basket = new Basket({ ownerId, items: [{ productName: 'Notebook', quantity: 2, unitPrice: 3.5 }] });
```

## Key takeaways

- Nested schemas let related data share validation and lifecycle rules.
- Embedded arrays work well for bounded values read with their parent.
- Choose references for independent or unbounded related data.

## Further reading

- [Mongoose Subdocuments](https://mongoosejs.com/docs/subdocs.html)
- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/)
