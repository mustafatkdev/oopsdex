---
title: Mongoose got a text that isn't a MongoDB ID
match: 'Cast to ObjectId failed for value'
example:
  - 'CastError: Cast to ObjectId failed for value "undefined" (type string) at path "_id" for model "User"'
  - 'CastError: Cast to ObjectId failed for value "new" (type string) at path "_id" for model "User"'
links:
  - https://mongoosejs.com/docs/api/mongoose.html#Mongoose.prototype.isValidObjectId()
  - https://expressjs.com/en/guide/routing.html
---

## Cause
An ID in MongoDB has 24 characters, from `0` to `9` and `a` to `f`. Something else came.
The value in the message shows the reason.

## Fix
1. If it's `undefined`, a variable was empty when the address was made, like
   `/users/${user.id}`. Look at the code that calls this address. MongoDB names the field
   `_id`, so `user.id` can be missing in the browser.
2. If it's a word like `new`, the wrong route answers. Put the fixed address first:
   ```js
   app.get("/users/new", showForm);
   app.get("/users/:id", showUser);
   ```
3. If there are spaces or a line break around a real ID, remove them: `id.trim()`
4. If it's `{ ... }`, you passed a whole object. Pass only its ID: `user._id`
5. A visitor can type anything into the address. Check it first, and answer with 404:
   ```js
   if (!mongoose.isValidObjectId(req.params.id)) {
     return res.status(404).send("Not found");
   }
   ```
