---
title: A Ruby variable is put directly into an SQL query
files: '*.rb'
match:
  - '\.(where|where\.not|having|exists\?|delete_by|destroy_by|update_all)[( ]\s*"[^"]*(=|<|>|LIKE|like|IN\s*\(|in\s*\()\s*''?%?#\{\s*[a-z@]'
  - '"[^"]*\b(SELECT\s.*\sFROM|INSERT INTO|UPDATE\s.*\sSET|DELETE FROM)\s[^?]*(=|<|>|LIKE|IN\s*\(|VALUES\s*\([^?]*)\s*''?%?#\{\s*[a-z@]'
  - '\.(where|having|find_by_sql)[( ]\s*"[^"]*(=|<|>|LIKE|like|\()\s*''?%?"\s*\+\s*[a-z@]'
except: '#\{[^}]*(quote|sanitize_sql|\.to_i\b)'
unsafe:
  - 'User.where("name = ''#{params[:name]}''")'
  - 'User.where("name LIKE ''%#{name}%''")'
  - 'User.find_by_sql("SELECT * FROM users WHERE id = #{id}")'
  - 'User.where("name = ''" + params[:name] + "''")'
safe:
  - 'User.where(name: params[:name])'
  - 'User.where("name = ?", params[:name])'
  - 'User.where("name LIKE ?", "%#{User.sanitize_sql_like(name)}%")'
  - 'User.where("#{table_name}.name = ?", name)'
  - 'User.where("id = #{connection.quote(id)}")'
links: https://guides.rubyonrails.org/security.html#sql-injection
---

## Risk
If the variable comes from a visitor, they can change the query. They could read other
people's data, log in as someone else or delete tables.

## Fix
1. Pass the value by name. Rails then makes it safe:
   `User.where(name: params[:name])`
2. If you need more than "is the same", write `?` and pass the value after a comma:
   `User.where("age > ?", params[:age])`
3. To search for a part of a text, clean `%` and `_` too:
   ```ruby
   User.where("name LIKE ?", "%#{User.sanitize_sql_like(name)}%")
   ```
   With SQLite, write `LIKE ? ESCAPE '\\'`, or it finds nothing when there is a `%`.
4. For `find_by_sql`, pass a list:
   `User.find_by_sql(["SELECT * FROM users WHERE id = ?", id])`

Don't put quotes around `?`. For column names, like in a sorted table, only accept names
from a fixed list, because `?` doesn't work there.
