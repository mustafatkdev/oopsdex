---
title: Java can't find a class while the program runs
match: '(ClassNotFoundException|NoClassDefFoundError): '
example:
  - 'java.lang.ClassNotFoundException: com.mysql.cj.jdbc.Driver'
  - 'Exception in thread "main" java.lang.NoClassDefFoundError: com/google/gson/Gson'
  - 'Caused by: java.lang.ClassNotFoundException: Main.class'
links:
  - https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html
  - https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html
---

## Cause
The program needs a class that Java doesn't have at the start. Mostly a library is
missing. Or Java was started with the wrong name or in the wrong folder.

## Fix
1. If the name is from a library, add the library. For `com.mysql.cj.jdbc.Driver` in
   `pom.xml`:
   ```xml
   <dependency>
     <groupId>com.mysql</groupId>
     <artifactId>mysql-connector-j</artifactId>
     <version>9.4.0</version>
   </dependency>
   ```
2. Without Maven or Gradle, name the file after `-cp`, and your own folder `.` too:
   `java -cp .:mysql-connector-j-9.4.0.jar Main`
   On Windows, write `;` instead of `:`, and put it all in quotes.
3. If it's your own class, start it without the ending: `java Main`, and not
   `java Main.class`. Upper and lower case counts.
4. If the file starts with `package shop;`, go to the folder above `shop`, and use the
   full name: `java shop.App`
5. If it only fails with `java -jar app.jar`, the libraries aren't in the file. Java
   ignores `-cp` together with `-jar`. Build one file with everything in it, with the
   Maven Shade plugin or the Shadow plugin of Gradle. Spring Boot does this by itself.
6. If it worked before, build everything again: `mvn clean package` or
   `./gradlew clean build`
