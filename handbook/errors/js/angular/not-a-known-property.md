---
title: Angular doesn't know this property
match: 'Can''t bind to ''[^'']+'' since it isn''t a known property of'
example:
  - 'error NG8002: Can''t bind to ''ngModel'' since it isn''t a known property of ''input''.'
  - 'NG8002: Can''t bind to ''user'' since it isn''t a known property of ''app-user-card''.'
links:
  - https://angular.dev/errors/NG8002
  - https://angular.dev/guide/templates/binding
---

## Cause
The template sets a property with `[ ]`, but this element doesn't have it. Often the
component that owns the template doesn't import what adds the property.

## Fix
1. For `ngModel`, import `FormsModule` in the component:
   ```ts
   import { Component } from '@angular/core';
   import { FormsModule } from '@angular/forms';

   @Component({
     selector: 'app-login',
     imports: [FormsModule],
     templateUrl: './login.html',
   })
   export class Login {
     name = '';
   }
   ```
2. For `formGroup` or `formControl`, it's `ReactiveFormsModule`, also from
   `@angular/forms`.
3. If it's your own component, like `app-user-card`, add its class to `imports`. If you
   also see `is not a known element`, this is the reason.
4. Otherwise, compare the name with the class of that component. `[user]` needs
   `user = input('')` or `@Input() user` there.
5. For an attribute of HTML, like `colspan` or `data-id`, write `attr.` in front:
   `<td [attr.colspan]="2">`
6. If your project has an `app.module.ts`, `imports` is in the `@NgModule` that declares
   the component.

Don't add `NO_ERRORS_SCHEMA`, which the message suggests. It only hides the error, and all
the next typing mistakes too.
