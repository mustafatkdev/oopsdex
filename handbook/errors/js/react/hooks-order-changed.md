---
title: A React component doesn't call the same hooks each time
match:
  - 'Rendered more hooks than during the previous render'
  - 'Rendered fewer hooks than expected'
  - 'Minified React error #3[01]0\b'
example:
  - 'Error: Rendered more hooks than during the previous render.'
  - 'Error: Rendered fewer hooks than expected. This may be caused by an accidental early return statement.'
  - 'Error: Minified React error #310; visit https://react.dev/errors/310 for the full message'
  - 'Error: Minified React error #300; visit https://react.dev/errors/300 for the full message'
links: https://react.dev/reference/rules/rules-of-hooks
---

## Cause
React knows the hooks of a component, like `useState`, only by their order. So all of
them must run on every render. Here, one is inside an `if` or a loop, or a `return` comes
first.

## Fix
1. Look for a `return` above a hook. It is often the one for "loading". Move all hooks to
   the top, above it:
   ```jsx
   function Profile({ user }) {
     const [open, setOpen] = useState(false);
     if (!user) return <p>Loading…</p>;
     return <p>{user.name}</p>;
   }
   ```
2. Don't put a hook into an `if`. Put the `if` into the hook:
   ```jsx
   useEffect(() => {
     if (user) document.title = user.name;
   }, [user]);
   ```
3. If a loop or `.map()` calls a hook, make a component for one item, and use the hook in
   there: `items.map((item) => <Item key={item.id} item={item} />)`
4. The ESLint plugin `eslint-plugin-react-hooks` finds these places before you run the
   code.
