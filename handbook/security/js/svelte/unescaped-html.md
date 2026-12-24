---
title: A Svelte page prints a variable as HTML without escaping it (XSS)
files: '*.svelte'
match:
  - '\{@html\s+[^\s''"`}]'
  - '\{@html\s+`[^`]*\$\{'
  - '\{@html\s+[''"][^''"]*[''"]\s*\+'
except:
  - '(?i)(sanitize|purify)'
  - '\{@html\s+\$(t|_)\([''"][^''"]*[''"]\)\s*\}'
unsafe:
  - '<div>{@html post.body}</div>'
  - '<div>{@html `<b>${name}</b>`}</div>'
  - '<div>{@html ''<b>'' + name + ''</b>''}</div>'
safe:
  - '<div>{post.body}</div>'
  - '<div>{@html DOMPurify.sanitize(post.body)}</div>'
  - '<p>{@html $t(''terms.text'')}</p>'
  - '<p>{@html ''Fixed <b>text</b>''}</p>'
links:
  - https://svelte.dev/docs/svelte/@html
  - https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
---

## Risk
If a visitor can write the text, they can add code that runs in other people's
browsers. This is called cross-site scripting (XSS).

## Fix
1. Print it as text: `<div>{post.body}</div>`. Svelte escapes it for you.
2. If it must be HTML, clean it right before you print it, for example with DOMPurify:
   ```svelte
   <script>
     import DOMPurify from "dompurify";
     let { post } = $props();
   </script>

   <div>{@html DOMPurify.sanitize(post.body)}</div>
   ```
   DOMPurify needs a browser. If Svelte also renders on the server, like in SvelteKit, use
   the `isomorphic-dompurify` package.
3. HTML that was made from Markdown needs this too. Many packages for Markdown leave a
   `<script>` or an `onerror` in the text as it is.
