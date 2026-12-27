---
title: The C or C++ code of this function is missing
match: 'undefined reference to [`‘'']'
example:
  - '/usr/bin/ld: main.c:(.text+0x1f): undefined reference to `sqrt'''
  - 'main.cpp:(.text+0x13): undefined reference to `add(int, int)'''
links:
  - https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html
  - https://en.cppreference.com/w/cpp/language/language_linkage
---

## Cause
The compiler knows that the function exists, because it saw the header. But at the end,
when it puts all parts together, the code of the function isn't there. The name is at the
end of the message.

## Fix
1. If the function is yours, name all your files in the command, and not only the first:
   `gcc main.c helper.c -o app`
   In CMake, add the file to `add_executable(app main.c helper.c)`.
2. If it's from a library, name the library at the end of the command, after your files:
   `gcc main.c -o app -lm`
   `-lm` is for math, like `sqrt`. For threads, it's `-pthread`. In CMake:
   `target_link_libraries(app m)`
3. If it says `std::`, you use `gcc` for C++. Use `g++` instead.
4. If it says `main`, no file has the function `main`, or its name has a typo.
5. If C++ uses a function from a C file, tell it so:
   ```cpp
   extern "C" {
   #include "helper.h"
   }
   ```
6. Compare the name and the types in the header with those in the `.c` or `.cpp` file. In
   C++, `add(int, int)` and `add(double, double)` are two functions.
