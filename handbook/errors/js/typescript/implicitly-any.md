---
title: TypeScript doesn't know the type of this parameter
match: '(Parameter|Binding element) ''[^'']+'' implicitly has an ''any'' type'
example:
  - 'src/users.ts(8,20): error TS7006: Parameter ''user'' implicitly has an ''any'' type.'
  - 'src/card.tsx(3,24): error TS7031: Binding element ''title'' implicitly has an ''any'' type.'
links:
  - https://www.typescriptlang.org/docs/handbook/2/functions.html
  - https://www.typescriptlang.org/tsconfig/#noImplicitAny
---

## Cause
A function gets a value, and nothing says which type it has. TypeScript can't guess it, so
somebody must write it. The setting `strict` in `tsconfig.json` asks for this.

## Fix
1. Write the type after the name:
   ```ts
   interface User { name: string }

   function greet(user: User) {
     return "Hello " + user.name;
   }
   ```
2. With `{ }`, the type comes after all names, and not inside:
   `function Card({ title }: { title: string })`
3. For an event in React, use the type of the element:
   `(event: React.ChangeEvent<HTMLInputElement>) => setName(event.target.value)`
4. If you write the function directly where it's used, TypeScript often knows the type:
   `users.map((user) => user.name)`. For that, the list itself needs a type:
   `const users: User[] = await response.json()`
5. If you really don't know the type, write `unknown`. TypeScript then makes you check the
   value before you use it.

Don't write `: any`, and don't turn off `strict`. TypeScript then no longer finds a typo
like `user.nmae`.
