---
title: TypeScript misses a value that this type needs
match: 'Property ''[^'']+'' is missing in type|is missing the following properties from type'
example:
  - 'src/app.tsx(9,5): error TS2741: Property ''title'' is missing in type ''{}'' but required in type ''Props''.'
  - 'src/app.tsx(8,19): error TS2739: Type ''{ title: string; }'' is missing the following properties from type ''Props'': size, color'
links:
  - https://www.typescriptlang.org/docs/handbook/2/objects.html#optional-properties
  - https://react.dev/learn/passing-props-to-a-component
---

## Cause
A type says which values an object must have, and one isn't there. The message names the
value and the type. In React, a component didn't get all its props.

## Fix
1. Add the value. In React: `<Card title="Hello" />`. In an object:
   `const card: Props = { title: "Hello" };`
2. If it may really be missing, put a `?` in the type:
   ```ts
   interface Props {
     title?: string;
   }
   ```
   Everywhere else, `title` can then be `undefined`. In React, you can give it a value for
   this case: `function Card({ title = "No title" }: Props)`
3. If you fill the object step by step, collect the values first, and make the object at
   the end. Then nothing can be missing.
4. If a function only needs some of the values, ask only for those:
   `function show(user: Pick<User, "name">)`
5. If the type comes from a package, look if a new version needs one more value.

Don't write `{} as Props`. The error is gone, but the value is still missing when the
program runs.
