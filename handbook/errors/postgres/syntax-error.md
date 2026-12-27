---
title: PostgreSQL can't understand this SQL query
match: 'syntax error at (or near "|end of input)'
example:
  - 'ERROR:  syntax error at or near "user"'
  - 'ERROR:  syntax error at end of input'
links:
  - https://www.postgresql.org/docs/current/sql-keywords-appendix.html
  - https://www.postgresql.org/docs/current/sql-syntax-lexical.html
---

## Cause
The mistake is at the word in quotes or right before it. "At end of input" means that
something is missing at the end, like a `)` or a value. In `psql`, a `^` shows the place.

## Fix
1. If the word is `user`, `order`, `group` or `table`, PostgreSQL uses it itself. Put it
   in double quotes, or better, choose another name like `users`:
   `SELECT "order" FROM "user"`
2. Look before the word. Often there is a comma too much, or one is missing:
   `SELECT id, FROM users`
3. If the query comes from MySQL, change these:
   - `` `name` `` becomes `"name"`, or just `name`
   - `AUTO_INCREMENT` becomes `GENERATED ALWAYS AS IDENTITY`
   - `LIMIT 5, 10` becomes `LIMIT 10 OFFSET 5`
4. If the query has a `?`, your database driver may want `$1` in Node.js and Go, or `%s`
   in Python. In `psql`, write a real value.
5. If the word is `)` after `IN (`, the list is empty. Don't run the query then.
6. If the word is a part of your data, like a name with a `'`, the value was put directly
   into the query. Pass it separately:
   `db.query("SELECT * FROM users WHERE name = $1", [name])`
   This also protects you: otherwise, a visitor could change your query.
