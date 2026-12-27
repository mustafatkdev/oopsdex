---
title: Prisma can't find the address of your database
match:
  - 'Environment variable not found: \w+'
  - 'PrismaConfigEnvError: Cannot resolve environment variable'
example:
  - 'error: Environment variable not found: DATABASE_URL.'
  - 'Error: PrismaConfigEnvError: Cannot resolve environment variable: DATABASE_URL.'
links:
  - https://www.prisma.io/docs/orm/more/development-environment/environment-variables
  - https://www.prisma.io/docs/orm/reference/prisma-config-reference
---

## Cause
Prisma takes the address of the database from an environment variable, mostly
`DATABASE_URL`, and it isn't set. Often it's in a file that Prisma doesn't read.

## Fix
1. Write it into a file named `.env`, next to `package.json`. Prisma doesn't read
   `.env.local`, also when Next.js does:
   `DATABASE_URL="postgresql://ana:password@localhost:5432/shop"`
2. Prisma 7 doesn't read `.env` by itself. Install `dotenv` with `npm install dotenv`, and
   make this the first line of `prisma.config.ts`:
   `import "dotenv/config";`
3. Run the command in the folder of the project, and not in another one.
4. Compare the name with the one in `env("...")`, letter by letter. It's in
   `schema.prisma`, or in `prisma.config.ts` since version 7.
5. On a server or on GitHub Actions, there is no `.env`. Set the variable in the settings
   there.

Your password is in this file. Add `.env` to `.gitignore`, so that it never gets into Git.
