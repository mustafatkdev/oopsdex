---
title: PHP calls a function on something that is empty
match: 'Call to a member function \w+\(\) on null'
example:
  - 'Error: Call to a member function format() on null'
  - 'PHP Fatal error:  Uncaught Error: Call to a member function format() on null in /app/index.php:3'
links:
  - https://www.php.net/manual/en/language.oop5.basic.php#language.oop5.basic.nullsafe
  - https://laravel.com/docs/eloquent#not-found-exceptions
---

## Cause
The code has `$something->format()`, and `$something` is `null`, so there is nothing in
it. Often a search in the database found nothing, and the next part still uses it.

## Fix
1. Go to the line in the message, and look at what stands before `->format()`. That is the
   empty one. Ask why: a wrong ID, no login, or an empty column?
2. If it must be there, stop early. In Laravel, this shows a 404 page:
   `$post = Post::findOrFail($id);`
3. If it may be missing, use `?->`. PHP 8 and newer then gives `null` instead of an error:
   `$post->published_at?->format('d.m.Y') ?? 'Not published'`
4. In Laravel, `auth()->user()` is `null` if nobody is logged in. Protect the page:
   `Route::get('/account', ...)->middleware('auth');`
5. In a long chain, like `$order->user->address->street()`, each part can be the empty
   one. Look at them one by one with `var_dump()`, or `dd()` in Laravel.

Don't write `?->` everywhere. If the value should be there, you hide the real mistake.
