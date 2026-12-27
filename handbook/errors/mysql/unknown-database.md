---
title: MySQL has no database with this name
match: 'Unknown database '''
example:
  - 'ERROR 1049 (42000): Unknown database ''shop'''
  - 'SQLSTATE[HY000] [1049] Unknown database ''shop'''
links:
  - https://dev.mysql.com/doc/refman/8.4/en/creating-database.html
  - https://hub.docker.com/_/mysql
---

## Cause
The server runs and your login works, but this database isn't there. It was never made,
or the name in your settings is different.

## Fix
1. See which databases you have: `mysql -u root -p -e "SHOW DATABASES"`
2. If yours is there, correct the name in the settings. In Laravel, it's `DB_DATABASE` in
   `.env`. On Linux, upper and lower case counts: `Shop` isn't `shop`.
3. If it isn't there, make it: `mysql -u root -p -e "CREATE DATABASE shop"`
4. Then make the tables, because a new database is empty. In Laravel:
   `php artisan migrate`. It also asks you if it should make the database.
5. If you changed `.env` and Laravel still uses the old name, clear the saved settings:
   `php artisan config:clear`
6. In Docker, `MYSQL_DATABASE` only counts when the database server starts for the first
   time. If you added it later, make the database yourself with step 3.

If the database was there yesterday, don't make a new one yet. You may be connected to
another server. Compare the host and the port first.
