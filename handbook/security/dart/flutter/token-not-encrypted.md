---
title: The Flutter app saves a login token without encryption
files: '*.dart'
match: '\.setString\(\s*[^,)]*([tT]oken|TOKEN|[pP]assword|PASSWORD|[sS]ecret|SECRET|\b[jJ]wt\b|JWT)'
except: '[pP]ush|PUSH|[fF]cm|FCM|[dD]evice[tT_]|DEVICE'
unsafe:
  - 'await prefs.setString(''token'', token);'
  - '_prefs.setString(StorageKeys.accessToken, value);'
  - 'sharedPreferences.setString("PASSWORD", password);'
safe:
  - 'await storage.write(key: ''token'', value: token);'
  - 'await prefs.setString(''language'', ''en'');'
  - 'await prefs.setString(''fcm_token'', token);'
links:
  - https://pub.dev/packages/flutter_secure_storage
  - https://pub.dev/packages/shared_preferences
---

## Risk
`shared_preferences` saves plain text. Somebody who gets the phone, a backup of it or
access to the files of the app can read the token, and use the account without the
password.

## Fix
1. Use the package `flutter_secure_storage`. Install it with
   `flutter pub add flutter_secure_storage`:
   ```dart
   final storage = FlutterSecureStorage();

   await storage.write(key: 'token', value: token);
   final token = await storage.read(key: 'token');
   ```
2. Delete the old value too, or it stays on the phone: `await prefs.remove('token');`
3. Delete the token when the person logs out: `await storage.delete(key: 'token');`
4. Never save the password itself. Save only a token that stops working after some time.

`shared_preferences` is fine for settings, like the language or a dark mode.
