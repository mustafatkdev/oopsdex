---
title: Mongoose waited for a connection to MongoDB that never came
match: 'buffering timed out after \d+ms'
example: 'MongooseError: Operation `users.find()` buffering timed out after 10000ms'
links:
  - https://mongoosejs.com/docs/connections.html
  - https://www.mongodb.com/docs/atlas/security/ip-access-list/
---

## Cause
The code asks the database, but there is no connection. Mongoose keeps the question for 10
seconds and then gives up. Either nobody called `mongoose.connect()`, or it failed.

## Fix
1. Connect once when the app starts, and wait for it. Only then start the server:
   ```js
   await mongoose.connect(process.env.MONGODB_URI);
   app.listen(3000);
   ```
   If the connection fails, you now see the real error right away.
2. Look further up in the log for this real error. "ECONNREFUSED" means that MongoDB isn't
   running. With MongoDB Atlas, your IP address may not be allowed yet.
3. Check that the address isn't empty: `console.log(Boolean(process.env.MONGODB_URI))`
4. In a script or a test, connect there too. It doesn't get the connection of your app.
5. With `mongoose.createConnection()`, make the model on this connection:
   `connection.model("User", userSchema)`. `mongoose.model()` uses another one.
6. If the project has Mongoose twice, one of them has no connection. Check it with
   `npm ls mongoose`.

Don't just make the time longer with `bufferTimeoutMS`. The error then only comes later.
