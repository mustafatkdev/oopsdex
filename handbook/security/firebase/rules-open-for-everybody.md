---
title: Everybody can change this Firebase database or its files
files:
  - 'firestore.rules'
  - 'storage.rules'
match:
  - '^\s*allow\s+[^:;]*(write|create|update|delete)[^:;]*:\s*if\s+true\s*(;|$)'
  - '^\s*allow\s+[^:;]*(write|create|update|delete)[^:;]*;'
  - '^\s*allow\s+[^:;]*(write|create|update|delete)[^:;]*:\s*if\s+request\.time\s*<\s*timestamp\.date\([^)]*\)\s*(;|$)'
unsafe:
  - 'allow read, write: if true;'
  - 'allow read, write;'
  - 'allow read, write: if request.time < timestamp.date(2027, 1, 31);'
safe:
  - 'allow read, write: if request.auth.uid == userId;'
  - 'allow read: if true;'
  - 'allow write: if false;'
links:
  - https://firebase.google.com/docs/rules/insecure-rules
  - https://firebase.google.com/docs/rules/basics
---

## Risk
The settings of a Firebase app are in every copy of the app, so everybody can talk to the
database directly. These rules are the only protection. Here, everybody can change or
delete everything, also without an account.

## Fix
1. Only let people change their own data. For Firestore:
   ```text
   match /users/{userId} {
     allow read, write: if request.auth != null && request.auth.uid == userId;
   }
   ```
2. If everybody may read something, like blog posts, allow only that:
   ```text
   match /posts/{postId} {
     allow read: if true;
     allow write: if false;
   }
   ```
   Your own server can still write, because the Admin SDK doesn't use these rules.
3. Send the new rules to Firebase: `firebase deploy --only firestore:rules`
   For files, it's `--only storage`.

A rule with a date, like the "test mode" makes it, is open for everybody until that day.
`if request.auth != null` alone isn't enough either: everybody can make an account, and
then change the data of all others.
