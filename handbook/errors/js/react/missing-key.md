---
title: The items of a React list have no key
match: 'Each child in a list should have a unique "key" prop'
example: 'Warning: Each child in a list should have a unique "key" prop.'
links: https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key
---

## Cause
React needs a name for each item of a list. With it, React knows which item is new, moved
or gone. This name is the `key`, and here it is missing.

## Fix
1. Use the id from your data:
   ```jsx
   {users.map((user) => <li key={user.id}>{user.name}</li>)}
   ```
2. If the item is your own component, the key belongs where you use it in `map`, and not
   inside of the component: `<UserRow key={user.id} user={user} />`
3. `<>...</>` can't have a key. Use its long form:
   ```jsx
   import { Fragment } from "react";

   {users.map((user) => (
     <Fragment key={user.id}>
       <dt>{user.name}</dt>
       <dd>{user.email}</dd>
     </Fragment>
   ))}
   ```
4. If there is a key already, it may be `undefined`. Check how the id is called in your
   data, for example `_id`.
5. If your data has no id, make one when you add the item, and save it with the item:
   `{ id: crypto.randomUUID(), name }`

Don't use the index of `map` if the list can change. Delete the first row, and the text
that somebody typed into it stays, but now next to another item.

`Math.random()` is even worse. All keys are new on every render, so React builds the whole
list again, and everything that was typed is lost.
