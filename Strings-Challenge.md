# Mobile Hacking Lab - Strings Challenge Writeup

**Author:** hemoo0700  
**Platform:** Mobile Hacking Lab  
**Target Package:** `com.mobilehackinglab.challenge`

---

## 1. Overview
In this challenge, the goal is to exploit an exported Android activity using a custom Deep Link and leverage Frida to invoke internal methods and dump the flag (`MHL{...}`) from the application's memory.

---

## 2. Static Analysis (`JADX-GUI`)
After decompiling the APK (`com.mobilehackinglab.challenge`) with JADX-GUI, I inspected `AndroidManifest.xml` and found an exported activity (`com.mobilehackinglab.challenge.Activity2`) configured with an `intent-filter` that accepts `android.intent.action.VIEW` for URIs matching `mhl://labs`.

Reviewing `MainActivity` and `Activity2` revealed two strict conditions required before `Activity2` loads the native library `libflag.so` and calls `getflag()`:

1. **SharedPreferences Check:** `Activity2` reads the key `UUU0133` from `DAD4` SharedPreferences and compares it with today's date (`dd/MM/yyyy`). This value is populated by the uncalled `KLOW()` method inside `MainActivity`.
2. **Deep Link Decryption Check:** `Activity2` takes the last path segment of the incoming URI, Base64-decodes it, and compares it against the AES-CBC decrypted output of `bqGrDKdQ8zo26HflRsGvVA==` (using key `your_secret_key_1234567890123456` and IV `1234567890123456`).
   * **Decrypted plaintext:** `mhl_secret_1337`
   * **Base64 encoded:** `bWhsX3NlY3JldF8xMzM3`
   * **Full valid URI:** `mhl://labs/bWhsX3NlY3JldF8xMzM3`

---

## 3. Dynamic Exploitation & Memory Scan (`Frida` & `ADB`)

### Frida Script (`solve.js`)
```javascript
Java.perform(function () {
    setTimeout(function () {
        Java.choose("com.mobilehackinglab.challenge.MainActivity", {
            onMatch: function (instance) {
                instance.KLOW();
                console.log("[+] KLOW() executed successfully!");
            },
            onComplete: function () {}
        });
    }, 1000);

    setTimeout(function () {
        var m = Process.getModuleByName("libflag.so");
        Memory.scan(m.base, m.size, "4d 48 4c 7b", {
            onMatch: function (address, size) {
                console.log("[!] Flag found: " + address.readCString());
            },
            onComplete: function () {}
        });
    }, 5000);
});
```

### Execution Commands
1. Attached Frida to the target application:
   ```bash
   frida -U -f com.mobilehackinglab.challenge -l solve.js
   ```
2. Triggered `Activity2` via ADB with the valid Deep Link:
   ```bash
   adb shell am start -W -a android.intent.action.VIEW -d "mhl://labs/bWhsX3NlY3JldF8xMzM3" -n com.mobilehackinglab.challenge/.Activity2
   ```

---

## 4. Flag
Once `Activity2` triggered `getflag()` inside `libflag.so`, the memory scan located the string in RAM and revealed the flag:

**`MHL{IN_THE_MEMORY}`**
