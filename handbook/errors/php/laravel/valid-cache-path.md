---
title: Laravel misses the folder for its finished pages
match: 'Please provide a valid cache path'
example: 'InvalidArgumentException: Please provide a valid cache path.'
links:
  - https://laravel.com/docs/structure#the-storage-directory
  - https://laravel.com/docs/configuration#configuration-caching
---

## Cause
Laravel saves finished pages in `storage/framework/views`, and this folder isn't there.
Git doesn't keep empty folders, so it can be missing after `git clone`, or on a server.

## Fix
1. In the folder of the project, make the folders. On Linux and macOS:
   ```bash
   mkdir -p storage/framework/sessions storage/framework/views
   mkdir -p storage/framework/cache/data
   ```
   On Windows, make the same folders in the Explorer.
2. Clear the saved settings. If they were saved while the folder was missing, Laravel
   still doesn't find it: `php artisan config:clear`
3. On a server, the user of the web server must be allowed to write there. On Ubuntu and
   Debian, it's `www-data`: `sudo chown -R www-data storage bootstrap/cache`
4. So that it doesn't happen again, put a file named `.gitignore` into each of these
   folders, and add it to Git. A new Laravel project has them already:
   ```text
   *
   !.gitignore
   ```
5. In Docker, look into `.dockerignore`. If `storage` is in there, make the folders in the
   `Dockerfile`.
