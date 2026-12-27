---
title: The React Native app saves a login token without encryption
files:
  - '*.js'
  - '*.jsx'
  - '*.ts'
  - '*.tsx'
match: 'AsyncStorage\.setItem\(\s*[^,)]*([tT]oken|TOKEN|[pP]assword|PASSWORD|[sS]ecret|SECRET|\b[jJ]wt\b|JWT)'
except: '[pP]ush|PUSH|[fF]cm|FCM|[dD]evice[tT_]|DEVICE'
unsafe:
  - 'await AsyncStorage.setItem(''token'', token);'
  - 'AsyncStorage.setItem("@shop:accessToken", data.access_token);'
  - 'AsyncStorage.setItem(STORAGE_KEYS.TOKEN, token)'
safe:
  - 'await SecureStore.setItemAsync(''token'', token);'
  - 'await AsyncStorage.setItem(''theme'', ''dark'');'
  - 'await AsyncStorage.setItem(''expoPushToken'', token);'
links:
  - https://reactnative.dev/docs/security
  - https://docs.expo.dev/versions/latest/sdk/securestore/
---

## Risk
`AsyncStorage` saves plain text. Somebody who gets the phone, a backup of it or access to
the files of the app can read the token, and use the account without the password.

## Fix
1. With Expo, install the package with `npx expo install expo-secure-store`, and use it:
   ```js
   import * as SecureStore from 'expo-secure-store';

   await SecureStore.setItemAsync('token', token);
   const token = await SecureStore.getItemAsync('token');
   ```
2. Without Expo, use the package `react-native-keychain`:
   `await Keychain.setGenericPassword('token', token);`
3. Delete the old value too, or it stays on the phone:
   `await AsyncStorage.removeItem('token');`
4. Never save the password itself. Save only a token that stops working after some time.

`AsyncStorage` is fine for settings, like the language or a dark mode.
