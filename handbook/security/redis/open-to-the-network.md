---
title: The Redis server accepts everybody
files: 'redis.conf'
match: '^\s*protected-mode\s+no\b'
unsafe: 'protected-mode no'
safe:
  - 'protected-mode yes'
  - '# protected-mode no'
links: https://redis.io/docs/latest/operate/oss_and_stack/management/security/
---

## Risk
Redis has no password at first. The protected mode only lets your own computer in until
you set one. Without it, everybody who can reach the server can read and delete
everything, and sometimes even run programs on it.

## Fix
1. Switch it on again: `protected-mode yes`
2. If only programs on the same computer use Redis, only listen there:
   ```text
   bind 127.0.0.1 -::1
   ```
3. If another computer needs it, set a long password and name the address of your private
   network. Then it also works with the protected mode on:
   ```text
   bind 127.0.0.1 10.0.0.5
   requirepass a-long-random-password
   ```
4. Restart Redis, and try it without the password. `redis-cli ping` should now say
   "NOAUTH Authentication required."

Never open port 6379 to the internet, not even with a password. In Docker, write
`127.0.0.1:6379:6379`, or remove `ports` if only other containers need it.
