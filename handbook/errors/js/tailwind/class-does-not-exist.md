---
title: Tailwind CSS doesn't know the class in this @apply
match: 'The `[^`]+` class does not exist'
example: 'The `border-border` class does not exist. If `border-border` is a custom class, make sure it is defined within a `@layer` directive.'
links:
  - https://v3.tailwindcss.com/docs/functions-and-directives#apply
  - https://ui.shadcn.com/docs/installation/manual
---

## Cause
Your CSS file has `@apply` with a class that Tailwind CSS 3 doesn't know. With shadcn/ui,
`border-border` means "a border in the color named `border`", and this color isn't in the
settings of Tailwind.

## Fix
1. For `border-border`, `bg-background` and similar ones, add the colors to
   `tailwind.config.js`:
   ```js
   theme: {
     extend: {
       colors: {
         border: "hsl(var(--border))",
         background: "hsl(var(--background))",
         foreground: "hsl(var(--foreground))",
       },
     },
   },
   ```
2. If they are there already, Tailwind may read another file. There must be only one, like
   `tailwind.config.js` or `tailwind.config.ts`, next to `package.json`.
3. For your own class, put it into a layer in the same CSS file:
   ```css
   @layer components {
     .card { padding: 1rem; }
   }
   ```
4. For a normal Tailwind class, look for a typo, or for a class that only exists in
   version 4. See yours with `npm ls tailwindcss`.
5. Start the dev server again after a change in the settings.

Don't delete the line with `@apply` only to stop the error. All borders then get another
color.
