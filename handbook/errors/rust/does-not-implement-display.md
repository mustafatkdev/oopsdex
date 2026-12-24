---
title: Rust doesn't know how to print this type
match: 'error\[E0277\]: `.+` doesn''t implement `(?:std::fmt::)?(?:Display|Debug)`'
example:
  - 'error[E0277]: `User` doesn''t implement `std::fmt::Display`'
  - 'error[E0277]: `User` doesn''t implement `Debug`'
links:
  - https://doc.rust-lang.org/std/fmt/
  - https://doc.rust-lang.org/book/ch05-02-example-structs.html
---

## Cause
`{}` needs a type that says how people should see it (`Display`). Your own types don't
have that by themselves, and neither do `Vec` and `Option`. `{:?}` shows a value for
developers (`Debug`), and your own types need one line for that.

## Fix
1. To look at a value while you work, use `{:?}`. Your own type also needs `derive`:
   ```rust
   #[derive(Debug)]
   struct User {
       name: String,
   }

   println!("{user:?}");
   ```
   `{user:#?}` puts each field on its own line.
2. For people who use the program, often one field is enough:
   `println!("{}", user.name);`
3. Or say how the whole type should look:
   ```rust
   impl std::fmt::Display for User {
       fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
           write!(f, "{}", self.name)
       }
   }
   ```
4. For a list of texts: `list.join(", ")`. For a path: `path.display()`
5. If the message says `()`, you print a function that gives nothing back.

Before you use `{:?}` for a type with a password or a key, remember that it shows every
field.
