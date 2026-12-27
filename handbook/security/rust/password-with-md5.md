---
title: Rust saves passwords with md5 or sha1
files: '*.rs'
match: '\b(md5::compute|Md5::digest|Sha1::digest|sha1::Sha1::from|Sha1::from)\([^;]*([pP]assw(or)?d|PASSW(OR)?D|\bpwd\b)'
unsafe:
  - 'let hash = md5::compute(password);'
  - 'let hash = Md5::digest(user.password.as_bytes());'
  - 'let hash = Sha1::digest(format!("{salt}{password}"));'
safe:
  - 'let hash = Argon2::default().hash_password(password.as_bytes())?;'
  - 'let name = md5::compute(&file);'
links:
  - https://docs.rs/argon2
  - https://docs.rs/password-hash
---

## Risk
`md5` and `sha1` are made to be fast. Somebody who steals the database can try billions
of passwords per second, and finds most of them. Many people use the same password for
their email too.

## Fix
1. Use the crate `argon2`. It is slow on purpose, and gives a different result each time,
   also for the same password:
   ```rust
   use argon2::{
       password_hash::{phc::PasswordHash, PasswordHasher, PasswordVerifier},
       Argon2,
   };

   let hash = Argon2::default().hash_password(password.as_bytes())?.to_string();

   // At the login:
   let saved = PasswordHash::new(&hash)?;
   let correct = Argon2::default()
       .verify_password(password.as_bytes(), &saved)
       .is_ok();
   ```
   This is for version 0.6. Older versions want a salt too.
2. The result is a text that starts with `$argon2id$`. It has the salt in it, so one
   column in the database is enough.
3. You can't turn the old values back into passwords. When somebody logs in, check the old
   way once, and then save the password they typed with `argon2`.

`sha256` isn't better for passwords, because it is just as fast.
