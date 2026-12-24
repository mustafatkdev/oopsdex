---
title: Vite can't find a file or package that the code imports
match:
  - 'Failed to resolve import "[^"]+" from "'
  - 'Roll(?:up|down) failed to resolve import "'
  - '\[UNRESOLVED_IMPORT\] Could not resolve '
example:
  - '[vite] Internal server error: Failed to resolve import "./Button" from "src/main.js". Does the file exist?'
  - 'Error: [vite]: Rolldown failed to resolve import "axios" from "/app/src/main.js".'
  - '[UNRESOLVED_IMPORT] Could not resolve ''./Button'' in src/main.js'
links:
  - https://vite.dev/config/shared-options.html#resolve-alias
  - https://vite.dev/config/shared-options.html#resolve-extensions
---

## Cause
The first name in the message is what the code imports, and the second is the file that
does it. Nothing was found there: the path is wrong, the package isn't installed, or Vite
doesn't know a short name like `@`.

## Fix
1. If the name starts with `./` or `../`, compare it with the real file. The path starts
   at the file that imports it, not at the main folder.
2. Compare capital letters too. `./button` finds `Button.js` on most Windows and Mac
   computers, but not on a Linux server. So it can fail only after a deploy.
3. Write the ending of files like `.vue` and `.svelte`: `import Card from "./Card.vue"`.
   Only `.js`, `.ts`, `.jsx`, `.tsx`, `.mjs`, `.mts` and `.json` can be left out.
4. If it is the name of a package, install it: `npm install <package>`
5. If it starts with `@/`, tell Vite in `vite.config.js` which folder that is:
   ```js
   import { fileURLToPath } from "node:url";
   import { defineConfig } from "vite";

   export default defineConfig({
     resolve: {
       alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
     },
   });
   ```

The build may suggest `external`. That only hides the problem: the import then fails in
the browser.
