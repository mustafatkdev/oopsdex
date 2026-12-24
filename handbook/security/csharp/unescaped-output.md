---
title: An ASP.NET page prints a variable as HTML without escaping it (XSS)
files:
  - '*.cshtml'
  - '*.razor'
  - '*.razor.cs'
match:
  - 'Html\.Raw\(\s*@?[^\s"@)]'
  - 'Html\.Raw\(\s*@?"[^"]*"\s*\+'
  - '\(MarkupString\)\s*[^\s"@)<]'
  - 'new MarkupString\(\s*[^\s"@)]'
except:
  - '(?i)(sanitiz|encode\()'
  - 'Json(Serializer)?\.Serialize\('
  - 'Html\.Raw\(\s*Url\.(Action|Page)\('
  - 'Html\.Raw\(\s*(T|Localizer)[(\[]"[^"]*"[)\]]'
unsafe:
  - '<p>@Html.Raw(Model.Comment)</p>'
  - '<p>@Html.Raw($"<b>{Model.Name}</b>")</p>'
  - '<p>@Html.Raw("<b>" + Model.Name + "</b>")</p>'
  - '<p>@((MarkupString)comment)</p>'
  - '<p>@(new MarkupString(comment))</p>'
safe:
  - '<p>@Model.Comment</p>'
  - '<p>@Html.Raw("Fixed <b>text</b>")</p>'
  - '<p>@Html.Raw(sanitizer.Sanitize(Model.Comment))</p>'
  - '<p>@((MarkupString)"Fixed <b>text</b>")</p>'
  - 'const settings = @Html.Raw(Json.Serialize(Model.Settings));'
  - 'const url = "@Html.Raw(Url.Action("Edit", "Posts", new { id = Model.Id }))";'
  - '<p>@Html.Raw(Localizer["Terms"])</p>'
links:
  - https://learn.microsoft.com/en-us/aspnet/core/security/cross-site-scripting
  - https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
---

## Risk
If a visitor can write the text, they can add code that runs in other people's
browsers. This is called cross-site scripting (XSS).

## Fix
1. Print it as text: `@Model.Comment`, or `@comment` in Blazor. ASP.NET escapes it for
   you.
2. If it must be HTML, clean it first, for example with the `HtmlSanitizer` package:
   ```cshtml
   @{ var sanitizer = new Ganss.Xss.HtmlSanitizer(); }
   <p>@Html.Raw(sanitizer.Sanitize(Model.Comment))</p>
   ```
   In Blazor, it's `(MarkupString)sanitizer.Sanitize(comment)`.
