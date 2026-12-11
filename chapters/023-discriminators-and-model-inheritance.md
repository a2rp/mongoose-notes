# Chapter 023: Discriminators and Model Inheritance

## Learning goals

Use discriminators for related document types that share one collection and understand when separate collections are clearer.

## 1. Shared base schema

Suppose a messaging app stores several kinds of notifications. They all have a recipient and creation date, while each type has specific fields.

```js
const options = { discriminatorKey: 'kind', timestamps: true };
const notificationSchema = new mongoose.Schema({
  recipient: { type: mongoose.Schema.Types.ObjectId, required: true },
  read: { type: Boolean, default: false }
}, options);
const Notification = mongoose.model('Notification', notificationSchema);
```

## 2. Define specialized discriminators

```js
const mentionSchema = new mongoose.Schema({ postId: mongoose.Schema.Types.ObjectId });
const MentionNotification = Notification.discriminator('MentionNotification', mentionSchema);

const inviteSchema = new mongoose.Schema({ teamName: { type: String, required: true } });
const InviteNotification = Notification.discriminator('InviteNotification', inviteSchema);
```

Discriminators share a base model/collection and use a discriminator key to identify the subtype. Mongoose adds the key automatically for documents created through the discriminator model.

## 3. Query and create subtype documents

```js
const invite = await InviteNotification.create({
  recipient: userId,
  teamName: 'Design'
});
const allNotifications = await Notification.find({ recipient: userId });
const invites = await InviteNotification.find({ recipient: userId });
```

Use the base model to query across types and a discriminator model when working with one subtype. Ensure required base and subtype fields are sensible.

## 4. When to choose another design

Discriminators are useful when types share most fields, lifecycle, and query patterns. Separate collections may be clearer when types differ greatly, have separate ownership or scaling requirements, or should be administered independently. Avoid treating inheritance as a substitute for thoughtful data modeling.

## Exercises

1. What does the discriminator key distinguish?
2. Can the base model query across discriminator types?
3. Give one reason to use separate collections instead.

### Answers

1. The subtype of each document in the shared collection.
2. Yes, it can query documents across its discriminators.
3. The types may have substantially different lifecycles or operational needs.

## Challenge: payment methods

Create a base `PaymentMethod` model with owner and active fields, then add `CardPayment` with `last4` and `BankPayment` with `bankName`. Keep sensitive full card/bank credentials out of these example documents.

### Solution outline

```js
const base = new mongoose.Schema({ owner: mongoose.Schema.Types.ObjectId, active: Boolean }, { discriminatorKey: 'methodType' });
const PaymentMethod = mongoose.model('PaymentMethod', base);
const CardPayment = PaymentMethod.discriminator('CardPayment', new mongoose.Schema({ last4: String }));
const BankPayment = PaymentMethod.discriminator('BankPayment', new mongoose.Schema({ bankName: String }));
```

## Key takeaways

- Discriminators model related document subtypes in one collection.
- The base model queries all types; specialized models target a subtype.
- Choose discriminators only when shared fields and lifecycle make sense.

## Further reading

- [Mongoose Discriminators](https://mongoosejs.com/docs/discriminators.html)
