---
title: A Swift variable is put directly into an SQL query
files: '*.swift'
match:
  - '"[^"]*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^?]*(=|<|>|LIKE|VALUES\s*\([^?]*)\s*''?%?\\\([a-z_]'
  - '"[^"]*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^"]*(=|<|>|LIKE|\()\s*''?%?"\s*\+\s*[a-z_]'
except: '\bliteral:|\bSQLRequest\b|\bSQL\('
unsafe:
  - 'let sql = "SELECT * FROM users WHERE name = ''\(name)''"'
  - 'sqlite3_exec(db, "DELETE FROM users WHERE id = \(user.id)", nil, nil, nil)'
  - 'let sql = "SELECT * FROM users WHERE name = ''" + name + "''"'
safe:
  - 'let sql = "SELECT * FROM users WHERE name = ?"'
  - 'let sql = "SELECT * FROM \(table) WHERE name = ?"'
  - 'try db.execute(literal: "UPDATE player SET name = \(name) WHERE id = \(id)")'
links:
  - https://www.sqlite.org/c3ref/bind_blob.html
  - https://github.com/groue/GRDB.swift#avoiding-sql-injection
---

## Risk
If the variable comes from somebody else, like a search field or a link, they can change
the query. They could read or delete data that they shouldn't see. A name with a `'` in
it, like O'Neil, also breaks the query.

## Fix
1. With SQLite, write `?` and pass the value later. The number counts from 1:
   ```swift
   let sql = "SELECT * FROM users WHERE name = ?"
   sqlite3_prepare_v2(db, sql, -1, &statement, nil)

   let copy = unsafeBitCast(-1, to: sqlite3_destructor_type.self)
   sqlite3_bind_text(statement, 1, name, -1, copy)
   ```
   `copy` tells SQLite to keep its own copy of the text.
2. With the package GRDB, pass the values as a list:
   ```swift
   try User.fetchAll(db, sql: "SELECT * FROM users WHERE name = ?", arguments: [name])
   ```

Don't put quotes around `?`. For table and column names, only accept names from a fixed
list, because `?` doesn't work there.
