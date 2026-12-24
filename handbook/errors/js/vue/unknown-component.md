---
title: Vue doesn't know this component
match: 'Failed to resolve component: \S'
example: '[Vue warn]: Failed to resolve component: user-card'
links:
  - https://vuejs.org/guide/components/registration.html
  - https://vuejs.org/guide/extras/web-components.html#using-custom-elements-in-vue
---

## Cause
The template uses a component that Vue can't find under this name. Often the import is
missing, or the name has a typing mistake. The page then shows nothing at this place. On
the finished website, there isn't even a warning.

## Fix
1. Import the component in the file that uses it:
   ```vue
   <script setup>
   import UserCard from "./UserCard.vue";
   </script>

   <template>
     <UserCard />
   </template>
   ```
2. Compare the name in the template with the import, letter by letter. `<user-card>` and
   `<UserCard>` are both fine.
3. Without `<script setup>`, the import isn't enough. Add the component to the list:
   `export default { components: { UserCard } };`
4. To use it everywhere without an import, add it in `main.js`, before `mount`:
   ```js
   const app = createApp(App);
   app.component("UserCard", UserCard);
   app.mount("#app");
   ```
5. For `RouterView` or `router-link`, `app.use(router)` is missing before `mount`.
6. If it's a real custom element of the browser, and not from Vue, say so in
   `vite.config.js`:
   ```js
   vue({
     template: {
       compilerOptions: { isCustomElement: (tag) => tag.startsWith("my-") },
     },
   })
   ```
