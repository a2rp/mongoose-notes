# Chapter 030: Data Modeling and Schema Design

## Learning goals

Choose between embedding and references based on access patterns, growth, and lifecycle—not habit.

## 1. Start with application queries

Before designing collections, list the questions your application must answer: “show an order with its line items,” “list recent messages for one conversation,” or “find all posts by one author.” The data shape should make common, important reads reasonable while keeping updates correct.

## 2. Embed bounded data read together

An order often embeds line-item snapshots because they belong to that order and are commonly shown with it:

```js
{
  customerId: ObjectId('...'),
  items: [
    { productId: ObjectId('...'), nameAtPurchase: 'Notebook', quantity: 2, unitPrice: 3.5 }
  ]
}
```

Keeping `nameAtPurchase` can preserve what the customer bought even if a product name changes later. The current product record can still be referenced for catalog details.

## 3. Reference independently managed or unbounded data

A user can have a very large number of event records. Storing every event in one growing array can create a large, frequently rewritten document. Store events separately with `userId` and query them by user and date, backed by an index that matches the access pattern.

## 4. Denormalize only with a plan

Copying a small display value into another document can reduce reads, but creates consistency work when the source changes. Decide whether the value is a historical snapshot or a current copy, and define which process updates it.

## 5. Add constraints and indexes from real needs

Use schema validation for application-side rules and MongoDB indexes for uniqueness/query performance. A referenced ObjectId does not automatically guarantee the target exists. Define deletion behavior in the application (restrict, cascade carefully, or preserve a snapshot).

## Exercises

1. Why might an order embed a product name snapshot?
2. Why should a user's unlimited activity history not usually be one embedded array?
3. What consistency cost comes with denormalization?

### Answers

1. To preserve the name as it was at purchase time and show it with the order.
2. The array can grow without bound, making the document large and expensive to update.
3. The application must keep duplicated values synchronized or treat them explicitly as snapshots.

## Challenge: model a course platform

Choose a structure for courses, enrollments, and lesson progress. Explain which values you would embed and which you would reference. Include one index for listing a student's enrollments.

### Example solution

Store course metadata in `courses`; store each enrollment in an `enrollments` collection with `studentId`, `courseId`, and bounded progress records or a separate progress collection if it can grow. Add `{ studentId: 1, createdAt: -1 }` for a student's enrollment list. The exact choice depends on course size and read/write patterns.

## Key takeaways

- Model data around important read and write patterns.
- Embed bounded related data; reference independently managed or unbounded data.
- Denormalization needs an explicit consistency policy.

## Further reading

- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [Mongoose Subdocuments](https://mongoosejs.com/docs/subdocs.html)
- [Mongoose Populate](https://mongoosejs.com/docs/populate.html)
