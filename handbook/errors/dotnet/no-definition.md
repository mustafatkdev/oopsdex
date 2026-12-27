---
title: This C# type doesn't have a method or value with this name
match: 'error CS1061: '
example: 'Program.cs(9,14): error CS1061: ''string'' does not contain a definition for ''Lenght'' and no accessible extension method ''Lenght'' accepting a first argument of type ''string'' could be found'
links:
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/cs1061
  - https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods
---

## Cause
The first name in quotes is the type, and the second one is what you want from it. The
type doesn't have it. Mostly it's a typo, or a `using` line is missing.

## Fix
1. Look for a typo: `Lenght` is `Length`. Upper and lower case counts too.
2. For `Select`, `Where`, `ToList` or `First`, add this at the top of the file:
   `using System.Linq;`
   For `ToListAsync` or `Include`, it's `using Microsoft.EntityFrameworkCore;`
3. An array and a `string` have `Length`, and a `List` has `Count`.
4. If the type is `object`, C# doesn't know what is in it. Ask for the real type:
   ```csharp
   if (value is string text)
   {
       Console.WriteLine(text.Length);
   }
   ```
5. If the type is `Task<...>`, an `await` is missing: `(await GetUserAsync()).Name`
6. If the method is your own, check that it's in this class, and that it's `public`.
7. If it's from a package, your version may not have it yet, or no longer. Look at its
   documentation, and at your version with `dotnet list package`.
