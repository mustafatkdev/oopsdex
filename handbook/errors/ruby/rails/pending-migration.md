---
title: Rails has database changes that didn't run yet
match: 'ActiveRecord::PendingMigrationError|Migrations are pending'
example:
  - 'ActiveRecord::PendingMigrationError'
  - 'Migrations are pending. To resolve this issue, run:'
links: https://guides.rubyonrails.org/active_record_migrations.html#running-migrations
---

## Cause
There is a new file in `db/migrate/`, but your database doesn't have this change yet. It
often comes after `git pull`: you got the file from somebody else, and every computer has
its own database.

## Fix
1. Run the changes: `bin/rails db:migrate`
2. Load the page again. To see what has run, use `bin/rails db:migrate:status`. `down`
   means that it didn't run yet.
3. If the error comes with the tests, the test database is behind:
   `bin/rails db:test:prepare`
4. If `db:migrate` fails, read the first error. Often a table is already there, because
   the change was made by hand or on another Git branch.
5. On a server, run it with each new version, before the app starts:
   `RAILS_ENV=production bin/rails db:migrate`

Don't use `db:reset` or `db:drop` to get rid of the message. They delete all your data.
Don't change a migration that has already run either. Make a new one.
