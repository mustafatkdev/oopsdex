---
title: MySQL isn't running, or it runs in Docker
match: 'Can''t connect to local (MySQL|MariaDB)?\s?server through socket'
example:
  - 'ERROR 2002 (HY000): Can''t connect to local MySQL server through socket ''/var/run/mysqld/mysqld.sock'' (2)'
  - 'ERROR 2002 (HY000): Can''t connect to local server through socket ''/run/mysqld/mysqld.sock'' (2)'
links:
  - https://dev.mysql.com/doc/refman/8.4/en/can-not-connect-to-server.html
  - https://dev.mysql.com/doc/refman/8.4/en/connecting.html
---

## Cause
With `localhost`, MySQL doesn't use the network but a file, the "socket". The file isn't
there. Mostly the server isn't running. If it runs in Docker, the file is inside the
container, and your computer can't see it.

## Fix
1. Start the server:
   - Ubuntu and Debian: `sudo systemctl start mysql`
   - macOS with Homebrew: `brew services start mysql`
   - MariaDB on Linux: `sudo systemctl start mariadb`
2. If it runs in Docker, use `127.0.0.1`. It is the same computer, but over the network:
   `mysql -h 127.0.0.1 -P 3306 -u root -p`
   In the settings of your app, change the host in the same way. The container needs
   `ports: "127.0.0.1:3306:3306"`.
3. If it stops again right away, read why: `sudo journalctl -u mysql -n 50`
   Often the disk is full.
4. If it runs and the file is in another place, ask the server where:
   `mysql -h 127.0.0.1 -u root -p -e "SELECT @@socket"`
   Then use this path: `mysql --socket=/path/to/mysqld.sock`

Don't delete the folder `/var/lib/mysql` to start fresh. All your databases are in it.
