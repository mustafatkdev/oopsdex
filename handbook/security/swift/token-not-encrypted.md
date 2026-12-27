---
title: The iPhone app saves a login token without encryption
files: '*.swift'
match:
  - '([dD]efaults|UserDefaults\S*)\.(set|setValue)\(.*forKey:\s*[^)]*([tT]oken|TOKEN|[pP]assword|PASSWORD|[sS]ecret|SECRET|\b[jJ]wt\b|JWT)'
  - '@AppStorage\(\s*"[^"]*([tT]oken|TOKEN|[pP]assword|PASSWORD|[sS]ecret|SECRET|\b[jJ]wt\b|JWT)'
except: '[pP]ush|PUSH|[fF]cm|FCM|[aA]pns|APNS|[dD]evice[tT_]|DEVICE|\((true|false|nil),'
unsafe:
  - 'UserDefaults.standard.set(token, forKey: "token")'
  - 'defaults.set(response.accessToken, forKey: Keys.accessToken)'
  - '@AppStorage("authToken") private var token = ""'
safe:
  - 'UserDefaults.standard.set(isDark, forKey: "darkMode")'
  - 'UserDefaults.standard.set(token, forKey: "deviceToken")'
  - 'UserDefaults.standard.set(true, forKey: "hasToken")'
  - '@AppStorage("darkMode") private var isDark = false'
links:
  - https://developer.apple.com/documentation/security/keychain-services
  - https://developer.apple.com/documentation/security/adding-a-password-to-the-keychain
---

## Risk
`UserDefaults` is a plain file that is made for settings. Somebody who gets a backup of
the phone or access to the files of the app can read the token, and use the account
without the password.

## Fix
1. Save it in the Keychain, which is encrypted:
   ```swift
   let query: [String: Any] = [
       kSecClass as String: kSecClassGenericPassword,
       kSecAttrAccount as String: "token",
       kSecValueData as String: Data(token.utf8),
   ]
   SecItemDelete(query as CFDictionary)
   let status = SecItemAdd(query as CFDictionary, nil)
   ```
   `status` must be `errSecSuccess`. `SecItemDelete` removes an old token first.
2. Delete the old value, or it stays on the phone:
   `UserDefaults.standard.removeObject(forKey: "token")`
3. The Keychain can keep a token after the app is deleted. So remove it when the person
   logs out.
4. Never save the password itself. Save only a token that stops working after some time.
