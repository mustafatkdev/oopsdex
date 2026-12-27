---
title: This Rust type can't do what the function needs
match:
  - 'error\[E0277\]: the trait bound `.+` is not satisfied'
  - 'error\[E0277\]: the type `.+` cannot be indexed by '
example:
  - 'error[E0277]: the trait bound `User: Serialize` is not satisfied'
  - 'error[E0277]: the type `[{integer}]` cannot be indexed by `i32`'
links:
  - https://doc.rust-lang.org/error_codes/E0277.html
  - https://serde.rs/derive.html
---

## Cause
A trait says what a type can do. The function needs a type with the trait after the `:`,
and yours, before the `:`, doesn't have it. `User: Serialize` means that `User` must be
able to turn into something like JSON.

## Fix
1. Often one line above your type is enough. The compiler mostly tells you which one:
   ```rust
   #[derive(Serialize)]
   struct User {
       name: String,
   }
   ```
   For a key in a `HashMap`, it's `#[derive(PartialEq, Eq, Hash)]`.
2. For `Serialize` and `Deserialize`, serde needs a feature for this line:
   `cargo add serde --features derive`
   And at the top of the file: `use serde::{Deserialize, Serialize};`
3. All types inside must have the trait too. If `User` has a field with the type
   `Address`, then `Address` needs the same line.
4. If the type is from another crate, look in its documentation for a feature like
   `serde`: `cargo add chrono --features serde`
5. If it says "cannot be indexed by `i32`", a place in a list must be a `usize`:
   `names[i as usize]`. Better, make `i` a `usize` from the start, because a number below
   0 becomes a very big one.
6. If you have the trait and it still fails, there may be two versions of the crate:
   `cargo tree --duplicates`
