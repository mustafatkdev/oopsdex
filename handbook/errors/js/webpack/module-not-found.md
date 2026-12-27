---
title: webpack or Next.js can't find an imported file
match: 'Module not found: (Error: )?Can''t resolve '''
example:
  - 'Module not found: Error: Can''t resolve ''./Button'' in ''/app/src'''
  - 'Module not found: Can''t resolve ''./Button'''
links:
  - https://nextjs.org/docs/messages/module-not-found
  - https://webpack.js.org/configuration/resolve/
---

## Cause
An `import` names a file or a package that isn't there. If the name starts with `./`,
`../` or `@/`, it's a file of your project. Otherwise it's a package.

## Fix
1. For a package, install it: `npm install <package>`. For `@acme/ui/button`, the package
   is `@acme/ui`.
2. For a file, check the path. It starts at the file that has the `import`, and `../` goes
   one folder up.
3. Compare upper and lower case. On Windows and macOS, `./button` also finds `Button.js`.
   On Linux, and so on most servers, it doesn't. To rename such a file in Git, use:
   `git mv button.js Button.js`
4. If it works on your computer but not on the server, check that the file is in Git, and
   that the package is in `package.json`.
5. For `@/`, the short path must be in `tsconfig.json` or `jsconfig.json`:
   ```json
   "compilerOptions": { "paths": { "@/*": ["./src/*"] } }
   ```
   Next.js reads this. In webpack itself, add it to `resolve.alias` too.
6. For `fs`, `path` or `crypto`: these only exist in Node.js, and not in the browser. Move
   this code to the server.
