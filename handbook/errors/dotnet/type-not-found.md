---
title: C# doesn't know this type or namespace
match: 'error CS0246: '
example: 'Program.cs(3,7): error CS0246: The type or namespace name ''Newtonsoft'' could not be found (are you missing a using directive or an assembly reference?)'
links:
  - https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/assembly-references
  - https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-add
---

## Cause
The code uses a name that isn't in your project. A package is missing, another project
isn't connected, or a `using` line isn't there. It can also be a typo.

## Fix
1. If the name is from a package, add the package in the folder of the project:
   `dotnet add package Newtonsoft.Json`
   Look for the right name on nuget.org. It can be longer than the one in the code.
2. If the name is from another project of yours, connect it:
   `dotnet add reference ../Shop.Core`
3. If the package is there, the `using` line at the top may be missing. For `JsonConvert`,
   it's `using Newtonsoft.Json;`. In Visual Studio and Rider, put the cursor on the name
   and press Alt+Enter, or Ctrl+. in VS Code.
4. Compare upper and lower case: `list<int>` isn't `List<int>`.
5. If it worked before, get the packages again: `dotnet restore`
6. If it's your own class, check its `namespace`, and that the file is in the folder of
   the project.

Fix the first one of these errors first. Many others often go away with it.
