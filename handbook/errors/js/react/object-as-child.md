---
title: React can't show an object as text
match:
  - 'Objects are not valid as a React child'
  - 'Minified React error #31\b'
example:
  - 'Error: Objects are not valid as a React child (found: object with keys {name}). If you meant to render a collection of children, use an array instead.'
  - 'Error: Minified React error #31; visit https://react.dev/errors/31?args[]=object%20with%20keys%20%7Bname%7D for the full message'
links: https://react.dev/learn/javascript-in-jsx-with-curly-braces
---

## Cause
There is an object in the braces of the JSX, like `{user}`. React can show text, numbers,
elements and lists of them, but it doesn't know what an object should look like.

## Fix
The message says what it found.

1. `object with keys {id, name}`: look for a variable with these keys. Show one of its
   values: `{user.name}` and not `{user}`
2. If the keys look like an error from an API, for example `{message}`, show the text:
   `{error.message}`
3. `[object Date]`: turn the date into text: `{date.toLocaleDateString()}`
4. `[object Promise]`: the value isn't there yet, or the component is `async`. Load it in
   `useEffect`, and save the result with `useState`. React 19 has another message for
   this: `async Client Component`.
5. Two pairs of braces make an object too. Write `{name}` and not `{{ name }}`.

To see what is in it for a moment, use `{JSON.stringify(user)}`.
