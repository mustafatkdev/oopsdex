---
title: Ruby calls a method on nil
match: 'undefined method [`''][^'']+'' for nil'
example:
  - 'NoMethodError (undefined method ''name'' for nil):'
  - 'undefined method `name'' for nil:NilClass (NoMethodError)'
links:
  - https://docs.ruby-lang.org/en/master/syntax/calling_methods_rdoc.html
  - https://guides.rubyonrails.org/active_record_querying.html
---

## Cause
`nil` means "nothing". The code has something like `user.name`, and `user` is `nil`. Often
a search found nothing, and the next part still uses it.

## Fix
1. Go to the line in the message. What stands before `.name` is the empty one. Print it
   with `p user`, and ask why it's empty.
2. If it must be there, stop early. In Rails, `find` shows a 404 page if there is nothing,
   but `find_by` gives `nil`:
   `@post = Post.find(params[:id])`
3. If it may be missing, use `&.`. It then gives `nil` instead of an error:
   `user&.name || "Guest"`
4. If it's a variable with `@`, look if it's set before. In Rails, a view only knows the
   ones that its own action has set. A typo, like `@pots`, is also just `nil`.
5. If the method is `[]`, a list or a hash is empty:
   `params[:user][:name]` fails without `user`. This doesn't: `params.dig(:user, :name)`

Don't write `&.` everywhere. If the value should be there, you hide the real mistake.
