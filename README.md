# CTF

Write-ups for CTF challenges I've solved, organized by platform and challenge name.

## Structure

```
CTF/
└── <Platform>/           e.g. Cybertalents, HackTheBox, TryHackMe, PicoCTF
    └── <Challenge Name>/
        ├── writeup.md    step-by-step solution
        └── ...            challenge files, artifacts, scripts used
```

## Index

| Platform | Challenge | Category | Flag |
|---|---|---|---|
| [Cybertalents](Cybertalents) | [Mobile App](Cybertalents/Mobile%20App/writeup.md) | Mobile Security / Reverse Engineering | `FLAG{JS_AND_CORDOVA_FTW}` |
| [TryHackMe](TryHackMe) | [Anthem](TryHackMe/Anthem/writeup.md) — technical (web RCE + PrintSpoofer) | Windows / Web (Umbraco CMS) — full box | `THM{REDACTED}` (live room) |
| [TryHackMe](TryHackMe) | [Anthem](TryHackMe/Anthem/anthem-writeup.md) — narrative (OSINT + RDP) | Windows / Web (Umbraco CMS) — full box | `THM{REDACTED}` (live room) |

## Notes

- Each write-up documents the actual commands run, in order, including dead ends (e.g. broken download links) — not just the clean final path.
- Where a challenge file had to be sourced from a mirror (original host down), that's credited in the write-up's Attribution section.
- Flags are shown in the clear only for retired/old challenges with public solve counts already in the hundreds; still-live or actively-scored challenges will have flags redacted.
