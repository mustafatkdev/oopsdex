---
title: Jest can't find a file that the app does find
match: 'Cannot find module ''[^'']+'' from '''
example:
  - 'Cannot find module ''@/lib/date'' from ''src/App.test.js'''
  - 'Cannot find module ''./Button'' from ''src/App.test.js'''
links:
  - https://jestjs.io/docs/configuration#modulenamemapper-objectstring-string--arraystring
  - https://nextjs.org/docs/app/guides/testing/jest
---

## Cause
Jest has its own settings and doesn't read those of Vite, webpack or TypeScript. So it
doesn't know a short path like `@/`. If the name starts with `./` or is a package, the
file is really missing.

## Fix
1. For `@/`, tell Jest what it means in `jest.config.js`:
   ```js
   moduleNameMapper: {
     "^@/(.*)$": "<rootDir>/src/$1",
   },
   ```
   Use the same folder as in `tsconfig.json` or `vite.config.js`. `<rootDir>` is the
   folder of the project.
2. For a path with `./`, check it from the file after "from", and compare upper and lower
   case. On a Linux server, `./button` doesn't find `Button.js`.
3. For a package, install it: `npm install --save-dev <package>`
4. For a TypeScript or JSX file, check that its ending is in the list
   `moduleFileExtensions`, if you have changed this setting.
5. For pictures and CSS files, use an empty file in tests:
   `"\\.(css|png|svg)$": "<rootDir>/test/empty.js"`
6. If the settings are right and the error stays, delete the saved files of Jest:
   `npx jest --clearCache`
