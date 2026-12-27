---
title: MySQL needs a value for this column
match: 'Field ''[^'']+'' doesn''t have a default value'
example:
  - 'ERROR 1364 (HY000): Field ''name'' doesn''t have a default value'
  - 'SQLSTATE[HY000]: General error: 1364 Field ''user_id'' doesn''t have a default value'
links:
  - https://dev.mysql.com/doc/refman/8.4/en/data-type-defaults.html
  - https://laravel.com/docs/eloquent#mass-assignment
---

## Cause
You add a row, but don't say anything about the column in the message. It must not be
empty, and it has no value that MySQL could take instead.

## Fix
1. Send the value too:
   ```sql
   INSERT INTO users (name, email) VALUES ('Ana', 'ana@example.com');
   ```
2. In Laravel, you may have sent it, but the model leaves it out. Add the column to
   `$fillable`:
   ```php
   protected $fillable = ['name', 'email'];
   ```
   Don't add columns that visitors must not change, like `is_admin`. Set these yourself:
   `$post->user_id = $request->user()->id;`
3. If there is a good normal value, give it to the column:
   ```sql
   ALTER TABLE users ALTER status SET DEFAULT 'new';
   ```
4. If the column may be empty, allow it. Use the type that the column has now:
   ```sql
   ALTER TABLE users MODIFY phone VARCHAR(20) NULL;
   ```
5. If the column is `id`, it doesn't count by itself. Add `AUTO_INCREMENT` to it.

Don't switch off the strict mode of MySQL. It then saves an empty text or a 0, and you
only see much later that the data is wrong.
