---
title: Everybody can change this Firebase Realtime Database
files: 'database.rules.json'
match: '"\.write"\s*:\s*"?\s*true\s*"?\s*(,|\}|/|$)'
unsafe:
  - '".write": true'
  - '".write": "true",'
  - '{ "rules": { ".read": true, ".write": true } }'
safe:
  - '".write": "auth.uid === $uid"'
  - '".write": false'
  - '".read": true'
links:
  - https://firebase.google.com/docs/rules/insecure-rules
  - https://firebase.google.com/docs/database/security
---

## Risk
The address of the database is in every copy of the app, so everybody can talk to it
directly. These rules are the only protection. Here, everybody can change or delete
everything, also without an account.

## Fix
1. Only let people read and change their own data:
   ```json
   {
     "rules": {
       "users": {
         "$uid": {
           ".read": "auth !== null && auth.uid === $uid",
           ".write": "auth !== null && auth.uid === $uid"
         }
       }
     }
   }
   ```
2. Remove `".write": true` from the top. A rule there also counts for everything below it,
   and a stricter rule further down can't take it back.
3. Send the new rules to Firebase: `firebase deploy --only database`

`"auth != null"` is better than `true`, but not enough: everybody can make an account, and
then change the data of all others.
