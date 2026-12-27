---
title: The MySQL server in Docker has no root password
files:
  - 'docker-compose.yml'
  - 'docker-compose.yaml'
  - 'compose.yml'
  - 'compose.yaml'
match: '^\s*(-\s*)?["'']?(MYSQL_ALLOW_EMPTY_PASSWORD|MARIADB_ALLOW_EMPTY_ROOT_PASSWORD)["'']?\s*[:=]\s*["'']?\w'
unsafe:
  - 'MYSQL_ALLOW_EMPTY_PASSWORD: yes'
  - '- MYSQL_ALLOW_EMPTY_PASSWORD=yes'
  - 'MARIADB_ALLOW_EMPTY_ROOT_PASSWORD: "1"'
safe:
  - 'MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}'
  - 'MYSQL_ALLOW_EMPTY_PASSWORD: ""'
  - '# MYSQL_ALLOW_EMPTY_PASSWORD: yes'
links:
  - https://hub.docker.com/_/mysql
  - https://hub.docker.com/_/mariadb
---

## Risk
Everybody who can reach the server can log in as `root` without a password, and read or
delete everything. With `ports: "3306:3306"`, that can be your whole network, or the
internet.

## Fix
1. Remove the line, also if it says `no`: every value switches it on. Set a password:
   ```yaml
   environment:
     MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
   ```
   Write the password in the file `.env`, and don't put that file in Git.
2. This only counts when the database is new. For one that exists, change the password in
   MySQL:
   ```sql
   ALTER USER 'root'@'%' IDENTIFIED BY 'a-long-password';
   ALTER USER 'root'@'localhost' IDENTIFIED BY 'a-long-password';
   ```
3. Only let your own computer in: `ports: "127.0.0.1:3306:3306"`. If only other services
   in the same file need the database, remove `ports`.

For tests, where the data is made up and the server is deleted afterwards, an empty
password is fine. Still use `127.0.0.1` in `ports`.
