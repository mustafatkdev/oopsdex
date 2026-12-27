---
title: The program used memory that isn't its own
match: '[Ss]egmentation fault'
example:
  - 'Segmentation fault (core dumped)'
  - 'zsh: segmentation fault  ./app'
links:
  - https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html
  - https://github.com/google/sanitizers/wiki/AddressSanitizer
---

## Cause
The program wanted to read or write at a place in memory that it may not use, so the
system stopped it. Often a pointer is `NULL`, an array is too short, or the memory was
already given back with `free`.

## Fix
1. Let the compiler find the line. Build the program like this, and run it again:
   `gcc -g -fsanitize=address main.c -o app`
   For C++, use `g++`. In the output, look for the first line with your own file, like
   `main.c:5`.
2. "SEGV on unknown address 0x000000000000" means that a pointer is `NULL`. Check it
   before you use it. `malloc` and `fopen` give `NULL` if they fail:
   ```c
   FILE *file = fopen("data.txt", "r");
   if (file == NULL) {
       perror("data.txt");
       return 1;
   }
   ```
3. "buffer-overflow" means that you went over the end. An array with 3 elements has the
   numbers 0, 1 and 2. A text needs one more place, for the `\0` at its end.
4. "use-after-free" means that you used memory after `free`.
5. With `scanf`, a number needs the `&`: `scanf("%d", &age);`
6. If a function calls itself again and again, the memory for it is full
   ("stack-overflow"). Check when it stops.

If the program no longer crashes after a small change, the mistake can still be there.
It doesn't crash every time. Only trust it when step 1 shows nothing.

If you didn't write the program, update it. You can't fix it with your own code.
