---
title: The server in front gets no answer from your app (502)
match:
  - 'responded with a status of 502 \('
  - 'Request failed with status code 502'
  - '(GET|HEAD|POST|PUT|PATCH|DELETE) https?://\S+ 502 \('
  - 'failed \(\d+: .+\) while connecting to upstream'
  - 'no live upstreams while connecting to upstream'
  - 'upstream prematurely closed connection'
example:
  - 'Failed to load resource: the server responded with a status of 502 (Bad Gateway)'
  - 'AxiosError: Request failed with status code 502'
  - 'GET http://localhost:8080/api/posts 502 (Bad Gateway)'
  - '[error] 19#19: *3 connect() failed (111: Connection refused) while connecting to upstream'
  - '[error] 19#19: *8 no live upstreams while connecting to upstream'
  - '[error] 19#19: *9 upstream prematurely closed connection while reading response header'
links:
  - https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/502
  - https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass
---

## Cause
A server in front, like nginx, passes each request on to your app. The app isn't running,
has crashed, or listens at another address. So the server in front has no answer to show.

## Fix
1. Check that your app runs, and read its log. If it has crashed, fix that error first.
2. Read the log of the server in front. For nginx, it's often `/var/log/nginx/error.log`.
   The address after `upstream:` is where it looked for your app.
3. Compare this address with the port of your app. In the settings of nginx, it's here:
   `proxy_pass http://127.0.0.1:3000;`
4. In Docker, `127.0.0.1` inside the nginx container is the container itself. Use the name
   of the service, like `http://app:3000`, and let your app listen on `0.0.0.0`.
5. For PHP, check that PHP-FPM runs. If the log says `No such file or directory`, the path
   after `fastcgi_pass` isn't the one after `listen` in the settings of PHP-FPM.
6. If the log says `prematurely closed connection`, nginx did reach your app, but the app
   stopped in the middle of the request. The reason is in the app's own log.
