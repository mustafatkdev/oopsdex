---
title: Go doesn't know this name
match: '\.go:\d+:\d+: undefined: \S+'
example:
  - './main.go:9:2: undefined: loadConfig'
  - './main.go:5:7: undefined: util.hidden'
links:
  - https://go.dev/doc/code
  - https://go.dev/tour/basics/3
---

## Cause
The program uses a function, a variable or a type, and Go can't find it. Often it's in
another file that Go doesn't read, or it's a typo.

## Fix
1. If the name is in another file of the same folder, don't run only one file.
   `go run main.go` doesn't see the others, but this does: `go run .`
2. Compare the name letter by letter. `loadconfig` and `loadConfig` are two names.
3. If the message has a dot, like `util.hidden`, the name is in another package. From
   there, you can only use names that start with a capital letter: `util.Hidden`
4. If it's a package, like `fmt`, the import is missing: `import "fmt"`
5. If you made the variable inside `if` or `for`, it only exists there. Write it before:
   ```go
   var name string
   if ok {
       name = "Ana"
   }
   ```
6. If the file is there and it still fails, look at its name and its first lines. A file
   like `config_linux.go`, or one with `//go:build linux`, is only used on Linux. A file
   that ends with `_test.go` is only used by `go test`.
