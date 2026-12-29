---
title: Expo wants to ask something, but nobody can answer
match:
  - 'Input is required, but ''npx expo'' is in non-interactive mode'
  - 'Port \d+ is unavailable and ''npx expo'' is running in non-interactive mode'
example:
  - 'CommandError: Input is required, but ''npx expo'' is in non-interactive mode.'
  - 'CommandError: Port 8099 is unavailable and ''npx expo'' is running in non-interactive mode, so it can''t prompt to use another port.'
links:
  - https://docs.expo.dev/more/expo-cli/
  - https://docs.expo.dev/accounts/programmatic-access/
---

## Cause
Expo has a question. On a build server, in a script or with `CI=1`, there is nobody to
answer, so it stops. The lines below the message show the question.

## Fix
1. Give the answer in the command or the settings:
   - "Use port 8082 instead?": take a free one, `npx expo start --port 8090`
   - "Select the platform to run": `npx expo run:android` or `npx expo run:ios`
   - "Use the EXPO_TOKEN environment variable": make a token on expo.dev, and save it as
     the secret `EXPO_TOKEN` on the build server. Never put it into Git.
   - The name of the app: set `android.package` and `ios.bundleIdentifier` in `app.json`.
2. On your own computer, run the command in a normal terminal, and not with `CI=1`. See if
   it's set with `echo $CI`, or in PowerShell with `echo $env:CI`
3. For any other question, answer it once on your own computer, and commit the files that
   Expo changed.
