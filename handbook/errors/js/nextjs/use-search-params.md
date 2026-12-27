---
title: Next.js wants Suspense around useSearchParams
match: 'useSearchParams\(\) should be wrapped in a suspense boundary'
example: 'useSearchParams() should be wrapped in a suspense boundary at page "/login". Read more: https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout'
links:
  - https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout
  - https://nextjs.org/docs/app/api-reference/functions/use-search-params
---

## Cause
`next build` makes the page before anybody visits it. The part after `?` in the address
isn't known then. So Next.js needs to know what it should show until the browser has it.
`next dev` doesn't show this error.

## Fix
1. Put the part that uses `useSearchParams()` into its own file, like `login-form.js`:
   ```jsx
   "use client";
   import { useSearchParams } from "next/navigation";

   export default function LoginForm() {
     const next = useSearchParams().get("next");
     return <p>{next}</p>;
   }
   ```
2. In `page.js`, without `"use client"`, put `Suspense` around it:
   ```jsx
   import { Suspense } from "react";
   import LoginForm from "./login-form";

   export default function Page() {
     return (
       <Suspense fallback={<p>Loading...</p>}>
         <LoginForm />
       </Suspense>
     );
   }
   ```
   It doesn't help to put `Suspense` inside the component that calls `useSearchParams()`.
   It must be around it.
3. If the message names a page that doesn't use it, look at its `layout.js` and at parts
   like the menu or statistics.
4. In a server page, you can also read the values without it. The page is then made for
   each visit: `const { next } = await searchParams`
