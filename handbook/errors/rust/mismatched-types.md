---
title: Rust needs another type here
match: 'error\[E0308\]: mismatched types'
example: 'error[E0308]: mismatched types'
links:
  - https://doc.rust-lang.org/error_codes/E0308.html
  - https://doc.rust-lang.org/book/ch08-02-strings.html
---

## Cause
A value has another type than the place where it is used. Rust doesn't change types by
itself, not even from `u32` to `u64`.

## Fix
Read the line with `expected` and `found` below the message. `expected` is what the place
needs, and `found` is what your code gives. Often a `help:` line has the fix.

1. expected `String`, found `&str`: make a `String` from the text: `"Ana".to_string()`
2. expected `&str`, found `String`: lend the text, don't give it away: `&name`
3. expected a number, found `&str`: the number is still text. Read it, and think of the
   case that it isn't a number:
   ```rust
   let age: u32 = text.parse().unwrap_or(0);
   ```
4. found `()`: the function gives nothing back. Remove the `;` at the end of its last
   line:
   ```rust
   fn add(a: i32, b: i32) -> i32 {
       a + b
   }
   ```
5. expected `Option<String>`, found `String`: put it into `Some(...)`. For a `Result`,
   use `Ok(...)`.
6. Two kinds of numbers: `u64::from(small)` works if every value fits. If not, use
   `u8::try_from(big)`, which can fail.

Be careful with `big as u8`: if the number is too large, you get a wrong one without an
error.
