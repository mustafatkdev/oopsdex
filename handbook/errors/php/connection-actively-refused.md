---
title: No database is running at this address on Windows
match: 'No connection could be made because the target machine actively refused it'
example:
  - 'SQLSTATE[HY000] [2002] No connection could be made because the target machine actively refused it'
  - 'mysqli_sql_exception: No connection could be made because the target machine actively refused it'
links:
  - https://www.php.net/manual/en/pdo.connections.php
  - https://www.apachefriends.org/faq_windows.html
---

## Cause
PHP reached the computer, but no program listens on this port. Mostly MySQL isn't
started, or it uses another port.

## Fix
1. Start MySQL. In XAMPP, open the Control Panel and click "Start" next to MySQL. In WAMP
   and Laragon, start all services.
2. If it stops again right away, click "Logs" next to it and read the last lines. Often
   another MySQL already uses the port. This shows it: `netstat -ano | findstr :3306`
3. Look which port MySQL uses. In XAMPP, it's next to the name. If it isn't 3306, write it
   into your settings, in Laravel into `.env`:
   ```text
   DB_HOST=127.0.0.1
   DB_PORT=3307
   ```
   In plain PHP: `new PDO("mysql:host=127.0.0.1;port=3307;dbname=shop", $user, $password)`
4. If you changed `.env` and nothing happens: `php artisan config:clear`
5. If MySQL runs in Docker, its port must be open for your computer. In `compose.yaml`:
   `ports: "127.0.0.1:3306:3306"`

If the message comes with a web address, it isn't about the database. Then the other
program, like an API on your own computer, isn't running.
