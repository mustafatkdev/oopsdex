---
title: React got something that isn't a component
match:
  - 'Element type is invalid: expected a string'
  - 'Minified React error #130\b'
example:
  - 'Error: Element type is invalid: expected a string (for built-in components) or a class/function (for composite components) but got: undefined.'
  - 'Error: Minified React error #130; visit https://react.dev/errors/130?args[]=undefined&args[]= for the full message'
links: https://react.dev/learn/importing-and-exporting-components
---

## Cause
The code shows something like `<Card />`, but `Card` is `undefined` or an object. Most
often, the import doesn't fit the export of the file.

## Fix
1. Find the component. The message or the lines below it name the one that shows it.
   Write `console.log(Card)` above the `return` there to see which one is empty.
2. Compare the import with the export. Only the first kind has no braces:
   ```jsx
   export default function Card() {}  // import Card from "./Card";
   export function Card() {}          // import { Card } from "./Card";
   ```
3. If it says `got: undefined` and the component comes from a list, like
   `const Icon = icons[name]`, the list has nothing under this name. Check that first:
   `return Icon ? <Icon /> : null;`
4. If it says `got: object`, the code often has the whole file: `import * as Card`.
   Import the component itself, as in step 2.
5. If it says `got: <Card />`, the variable already is an element. Write `{card}` and not
   `<card />`, or export the function and not `<Card />`.
