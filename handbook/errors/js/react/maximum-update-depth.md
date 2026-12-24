---
title: A React effect changes the state again and again
match:
  - 'Maximum update depth exceeded\.'
  - 'Minified React error #185\b'
example:
  - 'Maximum update depth exceeded. This can happen when a component calls setState inside useEffect, but useEffect either doesn''t have a dependency array, or one of the dependencies changes on every render.'
  - 'Error: Minified React error #185; visit https://react.dev/errors/185 for the full message'
links:
  - https://react.dev/reference/react/useEffect#my-effect-keeps-re-running-in-an-infinite-cycle
  - https://react.dev/learn/you-might-not-need-an-effect
---

## Cause
An effect sets the state, so React renders again. That starts the same effect again, and
so on. The effect has no list of dependencies, or something in the list is new on every
render.

## Fix
1. Give the effect its list. With `[]`, it runs only when the component appears:
   ```jsx
   useEffect(() => { loadUsers().then(setUsers); }, []);
   ```
2. Don't put an object, a list or a function in it that the component makes while it
   renders. It counts as changed each time, even with the same content. Make it inside
   the effect, and list only the simple values:
   ```jsx
   useEffect(() => {
     const options = { id };
     load(options).then(setUser);
   }, [id]);
   ```
   If you need it outside too, keep the same one with `useMemo` or `useCallback`.
3. If the effect sets a value that is in its own list, use the old value instead, and
   take it out of the list: `setCount((old) => old + 1)`
4. If you can calculate the value from others, you need no effect and no state:
   `const total = price * amount;`

On the finished website, a loop in `useEffect` often gives no message. The page only gets
slow, or it sends the same request again and again. So don't ignore this in development.
