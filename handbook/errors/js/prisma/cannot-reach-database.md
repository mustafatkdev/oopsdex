---
title: Prisma can't connect to the database server
match: 'Can''t reach database server at '
example: 'Can''t reach database server at `localhost:5432`'
links:
  - https://www.prisma.io/docs/orm/reference/error-reference
  - https://docs.docker.com/compose/how-tos/networking/
---

## Cause
Nothing answers at the address in the message. Either the database isn't running, or the
address in `DATABASE_URL` is wrong for the place where your app runs.

## Fix
1. Look if the database is running. In Docker: `docker compose ps`
2. If the app runs in Docker too, `localhost` means its own container. Use the name of the
   database service in `compose.yaml` instead:
   `DATABASE_URL="postgresql://ana:password@db:5432/shop"`
3. If only the database runs in Docker, `localhost` is right, but the service needs
   `ports: "127.0.0.1:5432:5432"`.
4. Compare the port. PostgreSQL mostly uses 5432, and MySQL uses 3306.
5. If the app starts together with the database, the database may need some more seconds.
   In `compose.yaml`, give it a `healthcheck`, and let the app wait for it with
   `condition: service_healthy`.
6. For a database on the internet, look at its page there. Free ones often sleep when
   nobody uses them. Some also only let in IP addresses that you have allowed.

Don't open your database to the whole internet only to make this work.
