---
title: Prisma can't save this value because it already exists
match: 'Unique constraint failed on the '
example:
  - 'Unique constraint failed on the fields: (`email`)'
  - 'Unique constraint failed on the constraint: `User_email_key`'
links:
  - https://www.prisma.io/docs/orm/reference/error-reference
  - https://www.prisma.io/docs/orm/reference/prisma-client-reference#upsert
---

## Cause
A field with `@unique` or `@id` must be different in every row. The new row has a value
that is already there. The message names the field.

## Fix
1. If a person typed the value, catch the error and show a clear message. Its code is
   `P2002`:
   ```ts
   try {
     await prisma.user.create({ data: { email } });
   } catch (error) {
     if (error.code !== "P2002") throw error;
     return res.status(409).send("This email is already used");
   }
   ```
2. If the row may already be there and you want to change it, use `upsert`:
   ```ts
   await prisma.user.upsert({
     where: { email },
     update: { name },
     create: { email, name },
   });
   ```
3. If a seed script gives this error the second time, use `upsert` there too.
4. If the field is `id`, don't set it yourself. After an import with fixed numbers,
   PostgreSQL still counts from the old one, and you need to set its counter:
   ```sql
   SELECT setval(pg_get_serial_sequence('"User"', 'id'), max(id)) FROM "User";
   ```

Checking with `findUnique` first isn't enough. Two requests can come at the same time, and
then both find nothing.
