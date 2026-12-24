---
title: The server in front waited too long for your app (504)
match:
  - 'responded with a status of 504 \('
  - 'Request failed with status code 504'
  - '(GET|HEAD|POST|PUT|PATCH|DELETE) https?://\S+ 504 \('
  - 'upstream timed out \('
example:
  - 'Failed to load resource: the server responded with a status of 504 (Gateway Time-out)'
  - 'AxiosError: Request failed with status code 504'
  - 'GET http://localhost:8080/api/reports 504 (Gateway Timeout)'
  - 'upstream timed out (110: Connection timed out) while reading response header from upstream'
links:
  - https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/504
  - https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout
---

## Cause
A server in front, like nginx, passed the request on to your app and got no answer in
time. nginx waits 60 seconds. Often something in the app is slow, like a database query,
or another API that it waits for.

## Fix
1. Read the log of nginx, often `/var/log/nginx/error.log`. With `while connecting to
   upstream`, it didn't reach your app at all. Check the address and the firewall.
2. With `while reading response header`, the app is too slow. Ask it without nginx, and
   measure the seconds:
   `curl -o /dev/null -w "%{time_total}" http://127.0.0.1:3000/api/reports`
3. If a database query is slow, load fewer rows, or add an index for the columns that you
   search in.
4. If your app waits for another API, stop after a few seconds and show a clear message:
   `await fetch(url, { signal: AbortSignal.timeout(5000) })`
5. If the work really takes minutes, like a large report, do it in the background. Answer
   at once, and let the page ask later if it's ready.
6. Only then give it more time in nginx: `proxy_read_timeout 120s;`
   For PHP, it's `fastcgi_read_timeout`.

Don't start with step 6. A longer limit often only hides the problem: people still wait,
and a few slow requests can keep the app busy for everybody.
