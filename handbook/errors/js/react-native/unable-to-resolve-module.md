---
title: React Native can't find an imported file or package
match: 'Unable to resolve module \S+ from'
example:
  - 'error: Error: Unable to resolve module ./Button from /app/src/App.js:'
  - 'Error: Unable to resolve module axios from /app/src/App.js: axios could not be found within the project'
links:
  - https://reactnative.dev/docs/troubleshooting
  - https://docs.expo.dev/workflow/using-libraries/
---

## Cause
An `import` names something that Metro can't find. Metro is the program that puts the
files of a React Native app together. A name with `./` or `../` is a file of your project.
Other names are packages.

## Fix
1. For a file, check the path. It starts at the file after "from", and `../` goes one
   folder up. Upper and lower case must be the same too. The message lists the names that
   Metro has tried.
2. For a package, install it. With Expo, use `npx expo install <package>`, which takes the
   version that fits. Otherwise: `npm install <package>`
3. If the package has parts for Android and iOS, build the app again after that. On a Mac,
   run `npx pod-install` first.
4. If the file is there and the name is right, Metro may still have old data. Stop it, and
   start it again:
   - React Native: `npx react-native start --reset-cache`
   - Expo: `npx expo start --clear`
5. For a short path like `@/Button`, Metro must know it. Expo reads it from
   `tsconfig.json`. Without Expo, you need the package `babel-plugin-module-resolver`.
6. For `fs`, `path` or `crypto`: these only exist in Node.js, and not on a phone. Look for
   a package made for React Native.
