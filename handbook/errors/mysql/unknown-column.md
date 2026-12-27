---
title: MySQL doesn't know this column
match: 'Unknown column ''[^'']+'' in '
example:
  - 'ERROR 1054 (42S22): Unknown column ''emial'' in ''field list'''
  - 'SQLSTATE[42S22]: Column not found: 1054 Unknown column ''Ana'' in ''where clause'''
links:
  - https://dev.mysql.com/doc/refman/8.4/en/problems-with-alias.html
  - https://dev.mysql.com/doc/refman/8.4/en/string-literals.html
---

## Cause
The query uses a column that the table doesn't have. The end of the message says where:
'field list' is the part after `SELECT` or `SET`, and 'where clause' the part after
`WHERE`.

## Fix
1. See which columns there are: `DESCRIBE users;` Then look for a typo.
2. If the "column" is really a value, like `Ana`, the quotes are missing:
   ```sql
   SELECT * FROM users WHERE name = 'Ana';
   ```
   In your program, don't add the quotes yourself. Use `?` and pass the value separately,
   or visitors can change your query.
3. If the column is new, the change of the table didn't run yet. In Laravel:
   `php artisan migrate`
4. In Laravel, "Unknown column 'updated_at'" means that the table has no columns for the
   time. Add `$table->timestamps()` in a new migration, or write
   `public $timestamps = false;` into the model.
5. If you made the name with `AS`, you can't use it in `WHERE`. Use `HAVING`, or write the
   whole thing again:
   ```sql
   SELECT city, COUNT(*) AS total FROM users GROUP BY city HAVING total > 1;
   ```
6. With more than one table, check that the column belongs to the table before the dot.
