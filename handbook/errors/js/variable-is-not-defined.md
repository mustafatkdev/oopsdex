---
title: JavaScript doesn't know this name
match:
  - 'ReferenceError: ([^dlsw\s]|d[^o]|l[^o]|s[^e]|w[^i]|do[^c]|lo[^c]|se[^s]|wi[^n])[\w$]* is not defined$'
  - 'ReferenceError: ([\w$]{1,5}|[\w$]{7}|[\w$]{9,11}|[\w$]{13}|[\w$]{15,}) is not defined$'
  - 'ReferenceError: Can''t find variable: \S'
example:
  - 'ReferenceError: total is not defined'
  - 'Uncaught ReferenceError: $ is not defined'
  - 'ReferenceError: Can''t find variable: total'
links:
  - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/Not_defined
  - https://vite.dev/guide/env-and-mode
---

## Cause
The code uses a name that was never created here. Often it's a typing mistake, a missing
`import`, or a variable that was created inside other `{ }`.

## Fix
1. Go to the line in the error and compare the name letter by letter, also the capital
   letters. If you mean a text, it needs quotes: `role === "admin"`
2. If it comes from another file or a package, import it:
   `import { readFileSync } from "node:fs";`
3. A variable from inside `{ }` doesn't exist outside. Create it before:
   ```js
   let total = 0;
   if (paid) {
     total = price;
   }
   console.log(total);
   ```
4. The first time, write `const` or `let` in front of the name.
5. `process` and `require` belong to Node.js, and the browser doesn't have them. With
   Vite, use `import.meta.env.VITE_API_URL`. Never put a secret there: every visitor can
   read it.
6. `onclick="save()"` doesn't find a function from a `<script type="module">`. Connect it
   in the script: `button.addEventListener("click", save);`
7. For `$`, load jQuery in a `<script>` above your own.
