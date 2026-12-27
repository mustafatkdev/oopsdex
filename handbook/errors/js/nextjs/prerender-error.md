---
title: Next.js couldn't make this page during the build
match: 'Error occurred prerendering page "'
example: 'Error occurred prerendering page "/dashboard". Read more: https://nextjs.org/docs/messages/prerender-error'
links:
  - https://nextjs.org/docs/messages/prerender-error
  - https://nextjs.org/docs/app/guides/lazy-loading
---

## Cause
`next build` runs each page once and saves the result, and this page failed. The line has
its address. The real error is next to it, mostly right below.

## Fix
1. Read the real error first. It often has the file and the line.
2. "window is not defined" or "localStorage is not defined": these only exist in the
   browser. Use them in `useEffect`, which doesn't run during the build:
   ```jsx
   useEffect(() => {
     setWidth(window.innerWidth);
   }, []);
   ```
   `"use client"` alone isn't enough. Next.js runs such a page during the build too.
3. "fetch failed": the page asks an API that isn't running during the build. If the page
   needs new data at every visit, write this into `page.js`:
   `export const dynamic = "force-dynamic"`
4. "Cannot read properties of undefined": some data is missing. Often an environment
   variable is set on your computer, but not where the build runs, like on Vercel.
5. Try it on your own computer with `npm run build`. `npm run dev` doesn't show this.

`force-dynamic` doesn't help against "window is not defined". The page then fails when
somebody opens it.
