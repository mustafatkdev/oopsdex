---
title: Rust code expects a value, but there is none
match: 'called `Option::unwrap\(\)` on a `None` value'
example: 'called `Option::unwrap()` on a `None` value'
links:
  - https://doc.rust-lang.org/std/option/
  - https://doc.rust-lang.org/book/ch06-03-if-let.html
---

## Cause
An `Option` has a value (`Some`) or none (`None`). `unwrap()` takes the value, and stops
the program if there is none. Here, for example, a list was empty or a key wasn't in a
map.

## Fix
1. Find the place. The line above the message names the file and the line. If it isn't
   your file, run it again with `RUST_BACKTRACE=1` and look for the first line with your
   code.
2. Find out why there is no value. If there should always be one, this is the real fix.
3. If it can be missing, say what happens then:
   ```rust
   if let Some(first) = names.first() {
       println!("{first}");
   } else {
       println!("The list is empty");
   }
   ```
4. Or use another value: `names.first().unwrap_or(&"nobody")`
5. In a function that gives back an `Option`, use `?`. It gives back `None` at once:
   `let first = names.first()?;`
6. In a function that gives back a `Result`, add an error for this case:
   `let port = port.ok_or("PORT is missing")?;`

If it really can't be missing, write `expect("why")` and not `unwrap()`. It stops the
program too, but the message says what was wrong.
