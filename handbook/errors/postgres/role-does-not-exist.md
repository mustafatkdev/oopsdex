---
title: PostgreSQL doesn't have a user with this name
match: '(FATAL|ERROR):\s+role "[^"]*" does not exist'
example:
  - 'FATAL:  role "ana" does not exist'
  - 'psql: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "bob" does not exist'
links:
  - https://www.postgresql.org/docs/current/app-createuser.html
  - https://hub.docker.com/_/postgres
---

## Cause
PostgreSQL calls a user a "role". If you don't give a name, `psql` uses the name of your
account on this computer, and the database doesn't have a user with that name.

## Fix
1. Log in with a user that exists. Mostly there is `postgres`: `psql -U postgres`
   On Linux, this can say "Peer authentication failed". Then use
   `sudo -u postgres psql`.
2. With Homebrew on macOS, it's the other way round: the user has the name of your
   account, and `postgres` is missing. Leave out `-U postgres`.
3. In your app, check the name in the settings, for example in `DATABASE_URL`. If it's
   empty, the name of your account is used there too.
4. To make a new user with a password: `createuser --pwprompt ana`
   On Linux, write `sudo -u postgres` in front.
5. In Docker, `POSTGRES_USER` only counts when the database is new. If you changed it
   later, make the user yourself, or start with an empty one: `docker compose down -v`

**Careful:** `docker compose down -v` deletes all data in the database. Only use it if you
don't need the data.
