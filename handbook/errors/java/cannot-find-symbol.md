---
title: Java doesn't know a name in your code
match: 'error: cannot find symbol|\.java:\[\d+,\d+\] cannot find symbol'
example:
  - 'Main.java:5: error: cannot find symbol'
  - '[ERROR] /app/src/main/java/Main.java:[3,5] cannot find symbol'
links:
  - https://docs.oracle.com/javase/tutorial/java/package/usepkgs.html
  - https://projectlombok.org/setup/maven
---

## Cause
The code uses a class, a variable or a method that Java can't find. The lines below the
error have the name after `symbol:`, and `location:` says where Java looked for it.

## Fix
1. Look for a typo. Upper and lower case counts: `string` is `String`, and `lenght()` is
   `length()`.
2. If it says `class List` or `class Scanner`, the import is missing. Write it at the top
   of the file: `import java.util.List;`
   Your editor can do it: Alt+Enter in IntelliJ, and Ctrl+. in VS Code.
3. If it says `variable`, you may have made it inside `{ }`. It only exists there. Make it
   before the `if` or the loop:
   ```java
   int total = 0;
   if (ok) {
       total = 5;
   }
   System.out.println(total);
   ```
4. If it's a method, look at the type after `location:`. Does this class really have it?
5. If only methods like `getName()` are missing, and the class has `@Data` or `@Getter`,
   Lombok isn't set up. Since Java 23, it must be named in the settings of the compiler
   plugin. The second link shows how.
6. If the class is from a library, add the library to `pom.xml` or `build.gradle`.
