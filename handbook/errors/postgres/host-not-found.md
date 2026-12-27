---
title: PostgreSQL's address has a host name that nobody knows
match: 'could not translate host name "[^"]*" to address'
example: 'could not translate host name "db" to address: Name or service not known'
links:
  - https://www.postgresql.org/docs/current/libpq-connect.html#LIBPQ-CONNSTRING-URIS
  - https://docs.docker.com/compose/how-tos/networking/
---

## Cause
The name in quotes should be the computer with the database, but it can't be found. `db`
is mostly the name of a service in Docker Compose. Only containers in the same network
know this name, and your own computer doesn't.

## Fix
1. If your app runs on your own computer and the database in Docker, use `localhost`. The
   service needs `ports: "127.0.0.1:5432:5432"`.
2. If both run in Docker, the name must be the one under `services:` in `compose.yaml`,
   and both must be in the same file or network. Look if the database is running with
   `docker compose ps`.
3. If the name has a part of your password in it, like `ss@localhost`, the password has an
   `@`. Write such characters in another way: `@` is `%40`, `#` is `%23`, `/` is `%2F` and
   `:` is `%3A`:
   ```text
   postgresql://ana:p%40ss@localhost:5432/shop
   ```
4. If it's the name of a real server, look for a typo. Then check it with
   `nslookup <name>`. Some names only work in the network of your company.
5. If a command like `docker build` needs the database, it can't work there: the other
   service isn't in the network during a build. Do this when the container starts.
