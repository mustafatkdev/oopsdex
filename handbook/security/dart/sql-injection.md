---
title: A Dart variable is put directly into an SQL query
files: '*.dart'
match:
  - '[''"].*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^?]*(=|<|>|LIKE|VALUES\s*\([^?]*)\s*[''"]?%?\$([a-z_]\w*([^\w.]|$)|\{[a-z_])'
  - '[''"].*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^?]*(=|<|>|LIKE|\()\s*[''"]?%?[''"]\s*\+\s*[a-z_]'
  - '\bwhere:\s*("[^"]*|''[^'']*)(=|LIKE)\s*[''"]?%?\$([a-z_]\w*([^\w.]|$)|\{[a-z_])'
unsafe:
  - 'db.rawQuery(''SELECT * FROM users WHERE id = $id'');'
  - 'db.rawQuery("SELECT * FROM users WHERE name = ''${user.name}''");'
  - 'final sql = ''DELETE FROM users WHERE id = '' + id;'
  - 'await db.delete(''users'', where: ''id = $id'');'
safe:
  - 'db.rawQuery(''SELECT * FROM users WHERE id = ?'', [id]);'
  - 'db.rawQuery(''SELECT * FROM $table WHERE $columnId = ?'', [id]);'
  - 'db.rawInsert(''INSERT INTO users (name) VALUES (?)'', [''user $i'']);'
  - 'await db.delete(''users'', where: ''$columnId = ?'', whereArgs: [id]);'
  - 'await db.execute(''CREATE TABLE $table ($columnId INTEGER PRIMARY KEY)'');'
links: https://github.com/tekartik/sqflite/blob/master/sqflite/doc/sql.md
---

## Risk
If the variable comes from somebody else, like a search field or a link, they can change
the query. They could read or delete data that they shouldn't see. A name with a `'` in
it, like O'Neil, also breaks the query.

## Fix
1. Write `?` and pass the value in a list. The database then never reads it as SQL:
   ```dart
   await db.rawQuery('SELECT * FROM users WHERE id = ?', [id]);
   ```
2. In `query`, `update` and `delete`, use `whereArgs`:
   ```dart
   await db.delete('users', where: 'id = ?', whereArgs: [id]);
   ```

Don't put quotes around `?`. For table and column names, only accept names from a fixed
list, because `?` doesn't work there.
