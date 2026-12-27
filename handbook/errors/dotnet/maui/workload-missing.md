---
title: .NET needs an extra part to build this app
match: 'NETSDK1147: '
example: 'error NETSDK1147: To build this project, the following workloads must be installed: maui-android'
links:
  - https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-workload-restore
  - https://learn.microsoft.com/en-us/dotnet/maui/get-started/installation
---

## Cause
The parts for Android, iOS and .NET MAUI (the successor of Xamarin) aren't in the normal
.NET. Microsoft calls such a part a "workload". The end of the message names the one that
is missing on this computer.

## Fix
1. Go to the folder of the project. This installs everything that it needs:
   `dotnet workload restore`
2. If it isn't allowed to write, open the terminal as administrator on Windows, or use
   `sudo` on macOS and Linux. Only do this if .NET was installed for all users.
3. With Visual Studio on Windows, use the Visual Studio Installer instead: "Modify", and
   then ".NET Multi-platform App UI development".
4. On GitHub Actions, add a step before the build:
   ```yaml
   - run: dotnet workload restore
   ```
5. After an update of .NET, the workload can be missing again, because it belongs to one
   version. Run step 1 again.

An app for iPhone needs a Mac with Xcode. On Linux, `maui` as a whole can't be installed,
but `maui-android` can. Then remove the other systems from `TargetFrameworks`.
