---
title: Go wants an element that the slice doesn't have
match: 'panic: runtime error: (index out of range \[|slice bounds out of range \[)'
example:
  - 'panic: runtime error: index out of range [5] with length 3'
  - 'panic: runtime error: slice bounds out of range [:5] with capacity 3'
links:
  - https://go.dev/tour/moretypes/7
  - https://pkg.go.dev/os#pkg-variables
---

## Cause
The number in `[ ]` is the element that the program wanted, and "length" is how many
there are. Counting starts at 0, so with length 3, the last one is number 2.

## Fix
1. In the list below the error, find the first line with a file of your own. The number
   after it is the line, like `main.go:7`.
2. Check the length before you use the element:
   ```go
   if len(os.Args) < 2 {
       fmt.Println("Usage: shop <file>")
       os.Exit(1)
   }
   file := os.Args[1]
   ```
   `os.Args[0]` is the program itself, and `os.Args[1]` is what you type after it.
3. In a loop, use `range`. It never goes too far:
   ```go
   for i, name := range names {
       fmt.Println(i, name)
   }
   ```
4. In a loop with a number, write `i < len(names)`, and not `i <= len(names)`.
5. To add an element, use `append`. `names[len(names)] = "Ana"` gives this error:
   `names = append(names, "Ana")`
6. If you split a text, it can have fewer parts than you think. Check `len(parts)` too.

Don't hide it with `recover()`. The program then goes on without the value it needs.
