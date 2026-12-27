---
title: pnpm can't find a package.json in this folder
match: 'ERR_PNPM_NO_IMPORTER_MANIFEST_FOUND|ERR_PNPM_NO_PKG_MANIFEST'
example:
  - 'ERR_PNPM_NO_IMPORTER_MANIFEST_FOUND  No package.json (or package.yaml, or package.json5) was found in "/home/ana".'
  - 'ERR_PNPM_NO_PKG_MANIFEST  No package.json found in /home/ana'
links:
  - https://pnpm.io/cli/install
  - https://pnpm.io/pnpm-cli
---

## Cause
The command runs in the wrong folder. Often it's one too high, because `git clone` makes a
new folder and you are still outside of it. The message shows where pnpm looked.

## Fix
1. Go into the folder of the project, and try again: `cd shop`
2. If you aren't sure where it is, look for the file. On macOS and Linux:
   `find . -name package.json -not -path "*/node_modules/*"`
   On Windows, use `dir` and look for `package.json`.
3. You can also stay where you are and name the folder: `pnpm --dir shop install`
4. On a build server like Vercel or Netlify, check the setting for the folder of the
   project. For Vercel, it's called "Root Directory".
5. In Docker, `COPY` must bring `package.json` into the image before `pnpm install` runs.
6. For a new project, make the file: `pnpm init`

Be careful with `pnpm add` in the wrong folder. It doesn't give this error, but makes a
new `package.json` there. If this happened, delete that file, `pnpm-lock.yaml` and
`node_modules` in the wrong folder.
