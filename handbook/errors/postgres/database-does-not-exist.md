---
title: PostgreSQL has no database with this name
match: '(FATAL|ERROR):\s+database "[^"]*" does not exist'
example:
  - 'FATAL:  database "shop" does not exist'
  - 'psql: error: connection to server at "127.0.0.1", port 5432 failed: FATAL:  database "ana" does not exist'
links:
  - https://www.postgresql.org/docs/current/app-createdb.html
  - https://hub.docker.com/_/postgres
---

## Cause
The server runs and your login works, but this database was never made, or its name is
different. If you don't give a name, `psql` looks for a database with the name of the
user.

## Fix
1. See which databases exist: `psql -U postgres -l`
2. If yours is there, correct the name in your settings. Upper and lower case counts:
   `Shop` isn't `shop`.
3. If it isn't there, make it: `createdb -U postgres shop`
   Many frameworks can do it too, like `bin/rails db:create`. Laravel asks you when you
   run `php artisan migrate`.
4. Then make the tables. A new database is empty.
5. If you only want to look around with `psql`, name a database that always exists:
   `psql -U ana -d postgres`
6. In Docker, `POSTGRES_DB` only counts when the database is new. If you changed it later,
   make the database yourself:
   `docker compose exec db createdb -U postgres shop`

If the database was there yesterday, don't make a new one yet. You may be connected to
another server. Compare the host and the port first.
