---
title: This React effect uses a value that isn't in its list
match: 'React Hook \w+ has (a missing dependency|missing dependencies): '
example:
  - 'React Hook useEffect has a missing dependency: ''loadPosts''. Either include it or remove the dependency array  react-hooks/exhaustive-deps'
  - 'React Hook useEffect has missing dependencies: ''id'' and ''page''. Either include them or remove the dependency array  react-hooks/exhaustive-deps'
links:
  - https://react.dev/learn/removing-effect-dependencies
  - https://react.dev/reference/eslint-plugin-react-hooks/lints/exhaustive-deps
---

## Cause
React only runs the effect again when a value in the list `[ ]` changes. The effect also
uses the one in the message, but it isn't in the list. So the page can show old data, for
example the posts of the last user.

## Fix
1. If it's a value, like `id`, add it to the list: `}, [id]);`
2. If it's a function of your component, move it into the effect. Then only the values
   that it uses belong in the list:
   ```jsx
   useEffect(() => {
     async function loadPosts() {
       const response = await fetch("/api/posts?user=" + id);
       setPosts(await response.json());
     }
     loadPosts();
   }, [id]);
   ```
   If you only add the function to the list, the effect runs after every render, because
   the function is a new one each time. With `setPosts` in it, that never ends.
3. If you only need the old value to change it, you don't need it in the list:
   `setCount((count) => count + 1)`
4. If the function doesn't use anything from the component, move it out of the component.

Don't switch the rule off with a comment. The effect then keeps working with old values,
and that is hard to find later.
