---
title: Rust doesn't know how long a borrowed value lives
match: 'error\[E0106\]: missing lifetime specifier'
example: 'error[E0106]: missing lifetime specifier'
links:
  - https://doc.rust-lang.org/error_codes/E0106.html
  - https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html
---

## Cause
A `&` only borrows a value that belongs to somebody else. If a `struct` keeps a `&str`,
or a function gives one back, Rust must know what it was borrowed from.

## Fix
1. The easiest way: don't borrow. A `String` belongs to the struct itself:
   ```rust
   struct User {
       name: String,
   }
   ```
2. A function that makes a new text must give back a `String`, not a `&str`:
   `fn label(n: i32) -> String { format!("No. {n}") }`
3. If a function gives back one of the values it got, connect them with a name like `'a`.
   It says: the result lives only as long as both `a` and `b`.
   ```rust
   fn longest<'a>(a: &'a str, b: &'a str) -> &'a str {
       if a.len() > b.len() { a } else { b }
   }
   ```
4. A struct that borrows on purpose needs the same: `struct User<'a> { name: &'a str }`
   Then the text must live longer than the `User`.
5. Use `&'static str` only for text that is written in the code, like `"Shop"`.

`'a` doesn't make a value live longer. If you give back a `&` to a variable of the
function, the next error is E0515. Then use step 2.
