---
title: Rails has no route for this address
match: 'No route matches \[[A-Z]+\]'
example:
  - 'ActionController::RoutingError (No route matches [GET] "/posts"):'
  - 'ActionController::RoutingError (No route matches [DELETE] "/posts/1"):'
links:
  - https://guides.rubyonrails.org/routing.html
  - https://guides.rubyonrails.org/working_with_javascript_in_rails.html
---

## Cause
Somebody asked for the address in the message, and `config/routes.rb` has nothing that
fits. The word in `[ ]` counts too: `GET` opens a page, and `POST`, `PATCH` and `DELETE`
change something.

## Fix
1. See which routes you have: `bin/rails routes`
   To search in them: `bin/rails routes -g posts`
2. If it's missing, add it in `config/routes.rb`:
   `resources :posts`
   With `only: [:index]`, all others are left out. Add the one you need.
3. If it says `[GET]` for a link that should delete something, use a button:
   `<%= button_to "Delete", @post, method: :delete %>`
   Or a link with Turbo:
   `<%= link_to "Delete", @post, data: { turbo_method: :delete } %>`
   `link_to ... method: :delete` no longer works by itself since Rails 7.
4. Don't write addresses by hand. `posts_path` always fits the route, and a typo in it
   gives a clear error.
5. For a picture or a CSS file on a server, the files may not be built yet:
   `RAILS_ENV=production bin/rails assets:precompile`

If the address is strange, like `/wp-login.php`, a bot asked for it. Nothing is broken,
and it just gets a 404 page.
