---
title: The request is larger than the server allows (413)
match:
  - 'responded with a status of 413 \('
  - 'Request failed with status code 413'
  - '(GET|HEAD|POST|PUT|PATCH|DELETE) https?://\S+ 413 \('
  - 'client intended to send too large body'
  - 'PayloadTooLargeError: request entity too large'
example:
  - 'Failed to load resource: the server responded with a status of 413 (Payload Too Large)'
  - 'AxiosError: Request failed with status code 413'
  - 'POST http://localhost:8000/api/photos 413 (Request Entity Too Large)'
  - '[error] 19#19: *17 client intended to send too large body: 5242881 bytes'
  - 'PayloadTooLargeError: request entity too large'
links:
  - https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/413
  - https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size
  - https://expressjs.com/en/5x/api/express/#expressjson
  - https://www.php.net/manual/en/ini.core.php#ini.post-max-size
---

## Cause
Somebody sends more than the server accepts, often a photo or another file. There can be
several limits: in nginx, in PHP and in your app. The smallest one wins.

## Fix
1. nginx allows 1 MB. If its log says `client intended to send too large body`, write a
   higher limit into `server { }`, and load the settings again with `nginx -s reload`:
   `client_max_body_size 20m;`
2. Express allows 100 KB of JSON. Give it more where you need it:
   `app.use(express.json({ limit: "5mb" }));`
3. PHP allows 2 MB for a file and 8 MB for everything. Change both in `php.ini`:
   ```ini
   upload_max_filesize = 20M
   post_max_size = 25M
   ```
   Plain PHP doesn't answer 413. `$_FILES` has an error, or `$_POST` is just empty.
4. Send less. Make photos smaller before the upload, and send files with `FormData`. As
   text inside JSON (Base64), a file gets a third larger.

If the browser shows a CORS error, but only for large files, it can be this problem too:
the 413 page of nginx often doesn't have the CORS header. The log of nginx shows it.

Don't switch the limit off. Then anybody can fill up your server with huge files.
