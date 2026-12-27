---
title: This MySQL table is already there
match: 'Table ''[^'']+'' already exists'
example:
  - 'ERROR 1050 (42S01): Table ''users'' already exists'
  - 'SQLSTATE[42S01]: Base table or view already exists: 1050 Table ''users'' already exists'
links:
  - https://dev.mysql.com/doc/refman/8.4/en/create-table.html
  - https://laravel.com/docs/migrations#running-migrations
---

## Cause
Something wants to make a table that the database already has. Maybe a migration stopped
in the middle, somebody made the table by hand, or you use the database of another app.

## Fix
1. Check that you are in the right database: `SELECT DATABASE();`
2. In Laravel, see which migrations have run: `php artisan migrate:status`
   "Pending" means that Laravel thinks this one didn't run yet.
3. If the table is empty, or you don't need what is in it, delete only this table. Then
   run the migration again:
   ```sql
   SELECT COUNT(*) FROM users;
   DROP TABLE users;
   ```
4. If you need the data, keep the table. Compare it with the migration:
   `DESCRIBE users;` If they are the same, tell Laravel that this one is done:
   ```sql
   INSERT INTO migrations (migration, batch)
   VALUES ('0001_01_01_000000_create_users_table', 1);
   ```
5. If two migrations make the same table, delete the newer one.
6. In your own SQL file, write `CREATE TABLE IF NOT EXISTS users (...)`. If the table is
   there but looks different, this doesn't change it.

**Careful:** `DROP TABLE` deletes the table with its data, and `php artisan migrate:fresh`
deletes all tables. Only use them on your own computer, and never on a server.
