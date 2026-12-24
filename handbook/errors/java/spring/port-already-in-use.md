---
title: Another program already uses the port of the Spring Boot app
match: 'Web server failed to start\. Port \d+ was already in use'
example: 'Web server failed to start. Port 8080 was already in use.'
links: https://docs.spring.io/spring-boot/how-to/webserver.html#howto.webserver.change-port
---

## Cause
Only one program can use a port at a time. Often it is the same app, still running from
before: in another terminal, or in your editor.

## Fix
1. Look for an earlier run of the app, and stop it with Ctrl+C or the stop button.
2. If you can't find it, ask which program has the port. The number of the process is the
   PID:
   - Linux and macOS: `lsof -nP -iTCP:8080 -sTCP:LISTEN`
   - Windows: `netstat -ano | findstr :8080`. The PID is at the end of the line.
3. Look at what it is before you stop it: `ps -p <PID>`, or on Windows
   `tasklist /FI "PID eq <PID>"`. Then stop it:
   - Linux and macOS: `kill <PID>`
   - Windows: `taskkill /PID <PID> /F`
4. Or use another port. Write it into `src/main/resources/application.properties`:
   ```
   server.port=8081
   ```
   Only for one start: `java -jar app.jar --server.port=8081`

The variable `SERVER_PORT` works too. With `server.port=0`, Spring Boot takes any free
port, which is good for tests.
