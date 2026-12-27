---
title: MongoDB already has a document with this value
match: 'E11000 duplicate key error'
example:
  - 'MongoServerError: E11000 duplicate key error collection: shop.users index: email_1 dup key: { email: "ana@example.com" }'
  - 'MongoServerError: E11000 duplicate key error collection: shop.users index: email_1 dup key: { email: null }'
links:
  - https://www.mongodb.com/docs/manual/core/index-unique/
  - https://www.mongodb.com/docs/manual/core/index-partial/
---

## Cause
The field must be different in every document, and this value is already there. The end of
the message shows the field and the value. `null` means that a second document doesn't
have the field at all: for MongoDB, that is the same value twice.

## Fix
1. If a person typed the value, catch the error and show a clear message:
   ```js
   try {
     await User.create({ email });
   } catch (error) {
     if (error.code !== 11000) throw error;
     return res.status(409).send("This email is already used");
   }
   ```
2. If the document may already be there and you want to change it, use `updateOne` with
   `{ upsert: true }`.
3. If the value is `null` and the field may be missing, make the rule only for documents
   that have it:
   ```js
   userSchema.index(
     { email: 1 },
     { unique: true, partialFilterExpression: { email: { $type: "string" } } },
   );
   ```
   Remove `unique: true` from the field itself.
4. The old index stays in the database, also when you change the code. Look for it with
   `db.users.getIndexes()` and delete it: `db.users.dropIndex("email_1")`

Checking with `findOne` first isn't enough. Two requests can come at the same time, and
then both find nothing.
