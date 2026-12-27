---
title: Row-level security is switched off for a table (Supabase)
files: '*.sql'
match: '^\s*(ALTER|alter)\s+(TABLE|table)\s.*\b(DISABLE|disable)\s+(ROW|row)\s+(LEVEL|level)\s+(SECURITY|security)'
unsafe:
  - 'ALTER TABLE posts DISABLE ROW LEVEL SECURITY;'
  - 'alter table public.posts disable row level security;'
safe:
  - 'ALTER TABLE posts ENABLE ROW LEVEL SECURITY;'
  - '-- ALTER TABLE posts DISABLE ROW LEVEL SECURITY;'
links:
  - https://supabase.com/docs/guides/database/postgres/row-level-security
  - https://www.postgresql.org/docs/current/ddl-rowsecurity.html
---

## Risk
With Supabase, the browser talks to the database directly, and the public key is in your
website. These rules are the only protection of a table. Without them, everybody can read,
change and delete all rows.

## Fix
1. Switch it on again: `ALTER TABLE posts ENABLE ROW LEVEL SECURITY;`
2. Then nobody can use the table until there is a rule (a "policy"). So say who may do
   what:
   ```sql
   CREATE POLICY "Everybody can read posts" ON posts
     FOR SELECT USING (true);

   CREATE POLICY "People can write their own posts" ON posts
     FOR INSERT TO authenticated
     WITH CHECK ((SELECT auth.uid()) = user_id);
   ```
3. If you switched it off because of the error "new row violates row-level security
   policy", a rule like the second one is missing. Add it instead.

If only your own server uses this database, and no browser does, it can be fine without
these rules. Then write `-- oopsdex:ignore` at the end of the line.
