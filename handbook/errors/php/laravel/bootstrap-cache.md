---
title: Laravel can't write into bootstrap/cache
match: 'bootstrap[\\/]cache directory must be present and writable'
example: 'The /var/www/shop/bootstrap/cache directory must be present and writable.'
links:
  - https://laravel.com/docs/deployment#directory-permissions
  - https://laravel.com/docs/structure#the-bootstrap-directory
---

## Cause
Laravel saves a list of your packages in `bootstrap/cache`. Either this folder is missing,
or the user that runs Laravel isn't allowed to write there.

## Fix
1. Look at the folder: `ls -ld bootstrap/cache`
2. If it isn't there, make it: `mkdir -p bootstrap/cache`
   Then add its `.gitignore` to Git, because Git doesn't keep empty folders. A new Laravel
   project has this file.
3. If it's there, give it to the user of the web server. On Ubuntu and Debian, that is
   `www-data`:
   ```bash
   sudo chown -R $USER:www-data storage bootstrap/cache
   sudo chmod -R ug+rwX storage bootstrap/cache
   ```
4. If it comes back after a while, somebody runs `php artisan` or `composer` with `sudo`.
   The new files then belong to `root`. Run them without `sudo`.
5. In Docker, do step 3 in the `Dockerfile`, after `COPY`.

Don't use `chmod 777`. Every user and every program on the server can then change these
files, and Laravel runs what is in them.
