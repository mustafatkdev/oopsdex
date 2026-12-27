---
title: MySQL got an empty value for a column that needs one
match: 'Column ''[^'']+'' cannot be null'
example:
  - 'ERROR 1048 (23000): Column ''user_id'' cannot be null'
  - 'SQLSTATE[23000]: Integrity constraint violation: 1048 Column ''user_id'' cannot be null'
links:
  - https://dev.mysql.com/doc/refman/8.4/en/working-with-null.html
  - https://laravel.com/docs/validation
---

## Cause
Your program sent `NULL`, which means "no value", for the column in the message. The
column doesn't allow that. So a variable in your program is empty, and you thought it had
a value.

## Fix
1. Look where the value comes from, and print it right before you save.
2. If it's `user_id`, the visitor is often not logged in. Only let people with a login
   use this page. In Laravel:
   `Route::post('/posts', [PostController::class, 'store'])->middleware('auth');`
3. If it comes from a form, compare the `name` of the field with the name in your program.
   `name="user_name"` doesn't fit `$request->input('username')`.
4. Check the form before you save, so that the person sees a clear message:
   `$data = $request->validate(['title' => 'required']);`
   Laravel turns an empty field into `null` by itself.
5. If the value may really be missing, allow it. Use the type that the column has now:
   ```sql
   ALTER TABLE posts MODIFY user_id BIGINT UNSIGNED NULL;
   ```

A default value of the column doesn't help here. MySQL only uses it if you leave the
column out of the query, and not if you send `NULL`.
