---
title: A Kotlin variable is put directly into an SQL query
files: '*.kt'
match:
  - '"[^"]*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^?]*(=|<|>|LIKE|VALUES\s*\([^?]*)\s*''?%?\$([a-z_]\w*([^\w.]|$)|\{[a-z_])'
  - '"[^"]*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^"]*(=|<|>|LIKE|\()\s*''?%?"\s*\+\s*[a-z_]'
  - '\.(delete|update)\(.*"[^"]*(=|LIKE)\s*''?%?\$(\{[a-z_][^"]*|[a-z_][^"]*)",\s*null\)'
unsafe:
  - 'db.rawQuery("SELECT * FROM users WHERE id = $id", null)'
  - 'db.rawQuery("SELECT * FROM users WHERE name = ''${user.name}''", null)'
  - 'db.execSQL("INSERT INTO users (id, name) VALUES (1, ''$name'')")'
  - 'val sql = "SELECT * FROM users WHERE name = ''" + name + "''"'
  - 'db.delete("users", "id = $id", null)'
safe:
  - 'db.rawQuery("SELECT * FROM users WHERE id = ?", arrayOf(id))'
  - 'db.rawQuery("SELECT * FROM $TABLE_USERS WHERE $COLUMN_ID = ?", arrayOf(id))'
  - 'db.delete("users", "id = ?", arrayOf(id))'
  - 'db.execSQL("DROP TABLE IF EXISTS $TABLE_USERS")'
  - 'db.rawQuery("SELECT * FROM users WHERE id IN ($marks)", ids)'
  - '@Query("SELECT * FROM users WHERE id = :id")'
links:
  - https://developer.android.com/privacy-and-security/risks/sql-injection
  - https://developer.android.com/training/data-storage/room/accessing-data
---

## Risk
If the variable comes from somebody else, like a search field, a link or another app, they
can change the query. They could read or delete data that they shouldn't see.

## Fix
1. Write `?` and pass the value in a list. The database then never reads it as SQL:
   ```kotlin
   db.rawQuery("SELECT * FROM users WHERE id = ?", arrayOf(id))
   ```
   The values must be text, so for a number write `arrayOf(id.toString())`.
2. It's the same for `delete` and `update`:
   ```kotlin
   db.delete("users", "id = ?", arrayOf(id))
   ```
3. With Room, write the name with a colon. Room passes the value safely:
   ```kotlin
   @Query("SELECT * FROM users WHERE id = :id")
   fun find(id: String): User?
   ```

Don't put quotes around `?`. For table and column names, only accept names from a fixed
list, because `?` doesn't work there.
