---
title: An Angular app switches the protection against foreign HTML off (XSS)
files: '*.ts'
match:
  - 'bypassSecurityTrust(Html|Script|Style|Url|ResourceUrl)\(\s*[^\s''"`)]'
  - 'bypassSecurityTrust(Html|Script|Style|Url|ResourceUrl)\(\s*`[^`]*\$\{'
  - 'bypassSecurityTrust(Html|Script|Style|Url|ResourceUrl)\(\s*[''"][^''"]*[''"]\s*\+'
except:
  - '(?i)(sanitize\w*\(|sanitized|purify)'
  - 'URL\.createObjectURL\('
unsafe:
  - 'this.html = this.sanitizer.bypassSecurityTrustHtml(comment);'
  - 'return this.sanitizer.bypassSecurityTrustHtml(`<b>${name}</b>`);'
  - 'this.link = this.sanitizer.bypassSecurityTrustUrl(''https://'' + address);'
safe:
  - 'this.html = this.sanitizer.sanitize(SecurityContext.HTML, comment);'
  - 'this.html = this.sanitizer.bypassSecurityTrustHtml(DOMPurify.sanitize(comment));'
  - 'this.icon = this.sanitizer.bypassSecurityTrustResourceUrl(''assets/logo.svg'');'
  - 'this.photo = this.sanitizer.bypassSecurityTrustUrl(URL.createObjectURL(file));'
links:
  - https://angular.dev/best-practices/security
  - https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
---

## Risk
Angular removes dangerous code from HTML and addresses by itself. This function says
"trust it, don't clean it". If a visitor can write the text, they can add code that runs
in other people's browsers. This is called cross-site scripting (XSS).

## Fix
1. Leave the function out. Angular then cleans the HTML for you, and `<b>` still works:
   `<div [innerHTML]="comment"></div>`
2. If it doesn't have to be HTML, print it as text: `<div>{{ comment }}</div>`
3. If Angular removes too much, like `style`, clean the HTML yourself with DOMPurify, and
   trust only the result:
   ```ts
   import DOMPurify from 'dompurify';

   this.html = this.sanitizer.bypassSecurityTrustHtml(DOMPurify.sanitize(comment));
   ```
4. For the address of an `<iframe>`, don't trust an address from a visitor. Take only the
   id from them, check it, and write the rest of the address yourself.
