# CyberTalents — Mobile Security — "Mobile App" — Write-up

**Author:** Marwan Alsaifi
**Category:** Mobile Security / Reverse Engineering
**Points:** 100
**Challenge link:** https://cybertalents.com/challenges/mobile-security/mobile-app
**Flag:** `FLAG{JS_AND_CORDOVA_FTW}`

**Attribution:** The official challenge download link (`s3-us-west-2.amazonaws.com/dr-hubchallenges/Reverse/mobapp.apk`) is dead — it returns `AccessDenied` for everyone regardless of login. The `mobapp.apk` in this folder is a mirrored copy of the same file, sourced from the [Revers3c-Team/CTF-writeups](https://github.com/Revers3c-Team/CTF-writeups) repository. Credit to them for preserving it. All analysis, decoding, and this write-up are my own work.

---

## 1. Recon — grabbing the target file

The challenge page gives a direct download link:

```
https://s3-us-west-2.amazonaws.com/dr-hubchallenges/Reverse/mobapp.apk
```

I tried pulling it straight away:

```bash
mkdir -p ~/practice/CTF/Cybertalents/scratch && cd ~/practice/CTF/Cybertalents/scratch
curl -sL -o mobapp.apk "https://s3-us-west-2.amazonaws.com/dr-hubchallenges/Reverse/mobapp.apk"
file mobapp.apk
```

Result: the "APK" was actually a 243-byte XML error document:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error><Code>AccessDenied</Code><Message>Access Denied</Message>...</Error>
```

So the S3 object is either gone or the bucket policy changed — this challenge is 7 years old, and that link is simply dead now. I confirmed it wasn't a login/session issue (same error logged in, in a browser). I also checked the Wayback Machine for a cached copy:

```bash
curl -s "http://web.archive.org/cdx/search/cdx?url=s3-us-west-2.amazonaws.com/dr-hubchallenges/Reverse/mobapp.apk&output=json"
# -> []   (nothing archived)
```

No luck there either. Since the file itself is what needs reversing (not some secret server-side check), I looked for a mirrored copy of the *same* binary — CyberTalents write-ups regularly commit the original challenge files into their GitHub repos. Found one:

```
https://github.com/Revers3c-Team/CTF-writeups/blob/master/CyberTalents/Competitions/CyberTeam%20Company%20Internship%20CTF/Mobile%20App/mobapp.apk
```

Pulled the raw file:

```bash
curl -sL -o mobapp.apk \
  "https://github.com/Revers3c-Team/CTF-writeups/raw/master/CyberTalents/Competitions/CyberTeam%20Company%20Internship%20CTF/Mobile%20App/mobapp.apk"
file mobapp.apk
```

```
mobapp.apk: Android package (APK), with classes.dex, with APK Signing Block
```

Good — 1.7 MB, real APK this time.

---

## 2. Static triage — what kind of Android app is this?

An APK is just a ZIP container, so before reaching for `apktool`/`jadx` I checked what tools I actually had on the box:

```bash
which apktool jadx unzip
```

`apktool` and `jadx` weren't installed, but `unzip` was — good enough to start, since I just need to inspect resources/assets first, not fully decompile Java.

```bash
mkdir -p extracted
unzip -oq mobapp.apk -d extracted
find extracted -maxdepth 3
```

Key finding in the tree:

```
extracted/assets/www/index.html
extracted/assets/www/js/index.js
extracted/assets/www/cordova.js
extracted/assets/www/cordova_plugins.js
extracted/assets/www/cordova-js-src
extracted/classes.dex
extracted/AndroidManifest.xml   (binary AXML — not human readable without aapt/apktool)
```

The presence of `assets/www/` + `cordova.js` + `cordova_plugins.js` is the giveaway: this isn't a native Java/Kotlin app, it's an **Apache Cordova (PhoneGap) app** — essentially a WebView shell that just loads local HTML/CSS/JS. That means the actual app logic (and probably the flag) lives in plain JavaScript under `assets/www/js/`, not in `classes.dex`. No need to decompile DEX at all for this one.

---

## 3. Digging into `index.js`

```bash
cd extracted/assets/www/js
wc -l index.js
```

```
49 index.js
```

Only 49 lines for a 131 KB file — screamed "one line is huge / minified or obfuscated." I checked line lengths to find the offender:

```bash
awk '{print NR": "length($0)}' index.js | sort -t: -k2 -n -r | head -5
```

```
48: 129487
...
```

Line 48 alone is ~129 KB. Peeked at the start of it:

```bash
sed -n '48p' index.js | cut -c1-300
```

```
	var flag = "W11bKCFbXStbXSlbK1tdXSsoWyFbXV0rW11bW11dKVsrIStbXStbK1tdXV0rKCFbXStbXSlbIStbXSshK1tdXSsoISFbXStbXSlbK1tdXSsoISFbXStbXSlbIStbXSshK1tdKyErW11dKyghIVtdK1tdKVsrIStbXV1dWyhbXVsoIVtdK1tdKVsrW11dKyhbIVtdXStbXVtbXV0pWyshK1tdK1srW11dXSsoIVtdK1tdKVshK1tdKyErW11dKyghIVtdK1tdKVsrW11dKyghIVtdK1tdKVs...
```

There it is — `var flag = "<big base64-looking blob>";`. That character set (`A-Za-z0-9+/=`) is classic base64.

---

## 4. Decoding layer 1: Base64

```bash
grep -o 'var flag = "[^"]*"' index.js | sed -E 's/var flag = "(.*)"/\1/' > ../../../flag_b64.txt
wc -c ../../../flag_b64.txt
base64 -d ../../../flag_b64.txt > ../../../flag_jsfuck.txt
head -c 200 ../../../flag_jsfuck.txt
```

Output after decoding:

```
[][(![]+[])[+[]]+([![]]+[][[]])[+!+[]+[+[]]]+(![]+[])[!+[]+!+[]]+(!![]+[])[+[]]+(!![]+[])[!+[]+!+[]+!+[]]+(!![]+[])[+!+[]]][...
```

The decoded content only uses six characters: `[ ] ( ) ! +`. That is the signature of **JSFuck** — a JavaScript obfuscation scheme that encodes any JS program using only those 6 symbols.

---

## 5. Decoding layer 2: JSFuck → real flag

JSFuck output is technically valid JavaScript, so the fastest way to "decode" it is to actually run it in a JS engine and see what it evaluates to. I used Node.js locally:

```bash
node -e "
const fs = require('fs');
const code = fs.readFileSync('flag_jsfuck.txt', 'utf8');
const result = eval(code);
console.log('RESULT:', result);
"
```

This threw a `SyntaxError` instead of returning cleanly — but the traceback itself leaked the payload, because the JSFuck was building a `Function(...)` object out of the literal flag text and trying to execute it as code:

```
<anonymous_script>:3
FLAG{JS_AND_CORDOVA_FTW}
    ^

SyntaxError: Unexpected token '{'
    at filter.Function (<anonymous>)
    ...
```

The flag string is right there in the error output, un-obfuscated:

```
FLAG{JS_AND_CORDOVA_FTW}
```

*(Note for later re-runs: only `eval` JSFuck payloads from files you've already inspected/trust the origin of — `eval` runs arbitrary code. This one was a known, previously-solved CTF challenge file, so the risk was minimal, but treat this as general practice, not a blanket habit.)*

---

## 6. Summary of the chain

```
mobapp.apk (Cordova app)
  └─ assets/www/js/index.js
       └─ var flag = "<base64>"
            └─ base64 decode
                 └─ JSFuck-encoded JS ([]()!+  only)
                      └─ eval() → SyntaxError traceback leaks:
                           FLAG{JS_AND_CORDOVA_FTW}
```

**Final flag:** `FLAG{JS_AND_CORDOVA_FTW}`

---

## 7. Files kept in this folder

| File | What it is |
|---|---|
| `mobapp.apk` | The original challenge APK (mirrored copy, since the official S3 link is dead) |
| `extracted/` | Unzipped contents of the APK (`AndroidManifest.xml`, `assets/www/...`, etc.) |
| `flag_b64.txt` | The base64 blob pulled out of `index.js` |
| `flag_jsfuck.txt` | The base64-decoded JSFuck payload |
| `writeup.md` | This write-up |

## 8. Lessons learned

- Always `file` a downloaded "binary" before trusting the extension — the first download was a 243-byte XML error page, not an APK.
- Old CTF challenge links rot. If the official host is dead, check the Wayback Machine first, then look for mirrored copies in public write-up repos (verify the hash/behavior matches before trusting it).
- Not every APK needs full `jadx`/`apktool` decompilation — check `assets/www` first; if `cordova.js` is present, the real logic is plain JS, not compiled Java.
- Multi-layer encoding (base64 → JSFuck) is easiest to peel by *executing* it in the right context rather than reading it by eye — Node's `eval` did in one line what manual JSFuck parsing would've taken forever.
