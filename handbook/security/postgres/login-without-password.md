---
title: PostgreSQL lets everybody in without a password
files: 'pg_hba.conf'
match: '^\s*host(ssl|nossl|gssenc|nogssenc)?\s+\S+\s+\S+\s+(0\.0\.0\.0/0|::0?/0|all|0\.0\.0\.0\s+0\.0\.0\.0)\s+trust\b'
unsafe:
  - 'host  all  all  0.0.0.0/0  trust'
  - 'hostssl all all ::/0 trust'
  - 'host	all	all	all	trust'
safe:
  - 'host  all  all  0.0.0.0/0  scram-sha-256'
  - 'host  all  all  127.0.0.1/32  trust'
  - 'local all all trust'
  - '#host all all 0.0.0.0/0 trust'
links:
  - https://www.postgresql.org/docs/current/auth-trust.html
  - https://www.postgresql.org/docs/current/auth-pg-hba-conf.html
---

## Risk
`trust` means that PostgreSQL doesn't ask for a password, and this address means every
computer. Everybody who can reach the server can log in as any user, also as `postgres`,
and read or delete everything.

## Fix
1. Give every user a password first, or nobody can log in after step 2. In `psql`, this
   asks for a new one: `\password ana`
2. Write `scram-sha-256` instead of `trust`:
   ```text
   host  all  all  0.0.0.0/0  scram-sha-256
   ```
3. Better: only allow the computers that need it, like your own network. PostgreSQL uses
   the first line that fits, so no line above may still say `trust` for them:
   ```text
   host  shop  ana  10.0.0.0/24  scram-sha-256
   ```
4. Load the file again. You don't need a restart: `SELECT pg_reload_conf();`
5. If the database was open to the internet, look for users that you don't know with
   `\du`, and change all passwords that are saved in it.
