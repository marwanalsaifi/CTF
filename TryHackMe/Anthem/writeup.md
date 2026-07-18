# TryHackMe — "Anthem" — Write-up

**Author:** Marwan Alsaifi
**Category:** Windows / Web (Umbraco CMS) — Full box (user + root)
**Target:** `10.112.128.123`
**Flags:** `THM{G!T_G00D}`, `THM{L0L_WH0_D15}`, `THM{AN0TH3R_M3TA}`, `THM{L0L_WH0_US3S_M3T4}` (recon, no auth needed), `THM{N00T_NO0T}` (user.txt), `THM{Y0U_4R3_1337}` (root.txt)

---

## 1. Port scan

```
PORT     STATE SERVICE       VERSION
80/tcp   open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| rdp-ntlm-info:
|   Target_Name: WIN-LU09299160F
|   NetBIOS_Domain_Name: WIN-LU09299160F
|   NetBIOS_Computer_Name: WIN-LU09299160F
|   DNS_Domain_Name: WIN-LU09299160F
|   DNS_Computer_Name: WIN-LU09299160F
|   Product_Version: 10.0.17763
|_  System_Time: 2026-07-18T15:08:04+00:00
| ssl-cert: Subject: commonName=WIN-LU09299160F
| Not valid before: 2026-07-17T15:03:37
|_Not valid after:  2027-01-16T15:03:37
|_ssl-date: 2026-07-18T15:09:04+00:00; 0s from scanner time.
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows
```

Only two ports open: HTTP (80) and RDP (3389). Build `10.0.17763` = Windows Server 2019. Port 80 identifies as `Microsoft HTTPAPI httpd 2.0` rather than plain IIS, and port 3389's self-signed cert confirms the real hostname, `WIN-LU09299160F`.

---

## 2. Web recon — Umbraco CMS blog, page by page via View Source

Port 80 is an Umbraco CMS blog, "Anthem.com." Rather than fetching pages with a tool, I browsed it directly and used the browser's **View Source** (`view-source:`) on each page — this is how all four of the following recon-phase flags were actually found, not through any tooling.

**`http://10.112.128.123/archive/we-are-hiring/`**

Rendered content: a "we're hiring" post, byline **Jane Doe**, asking applicants to send a CV to **`JD@anthem.com`**.

Viewing source on this same page turned up a flag in the site's search-bar placeholder — an element present in the header on every page of the site, not just this one:

```html
<input type="text" name="term" placeholder="Search...    THM{G!T_G00D}" />
```

**`view-source:http://10.112.128.123/authors/jane-doe/`**

Jane's author bio page. Its "Website" field is a flag rather than an actual link:

```
THM{L0L_WH0_D15}
```

**`view-source:http://10.112.128.123/robots.txt`**

```
UmbracoIsTheBest!

# Use for all search robots
User-agent: *

# Define the directories not to crawl
Disallow: /bin/
Disallow: /config/
Disallow: /umbraco/
Disallow: /umbraco_client/
```

The first line isn't a directive or a comment — `robots.txt` has no bare-line comment syntax — it's a password sitting above the real rules.

**`view-source:http://10.112.128.123/archive/a-cheers-to-our-it-department/`**

This post is a poem about "our beloved admin." Viewing source revealed a second hidden flag, in the page's `<meta property="og:description">` tag:

```
THM{AN0TH3R_M3TA}
```

**`view-source:http://10.112.128.123/archive/we-are-hiring/`** (source pass)

Same trick on the other post — another flag in its own `og:description` meta tag:

```
THM{L0L_WH0_US3S_M3T4}
```

---

## 3. OSINT — turning the poem and the robots.txt line into credentials

The "cheers to our IT department" poem:

> *Born on a Monday, Christened on Tuesday, Married on Wednesday, Took ill on Thursday, Grew worse on Friday, Died on Saturday, Buried on Sunday. That was the end…*

A Google search identified this as the traditional English nursery rhyme **"Solomon Grundy."** Combined with the `JD@anthem.com` (Jane Doe) email pattern from the hiring post, the admin's account should follow the same first-initial-last-initial convention:

```
Username: SG@anthem.com
Password: UmbracoIsTheBest!   (from robots.txt)
```

---

## 4. Umbraco backoffice login

```
http://10.112.128.123/umbraco#/umbraco
```

Logged in with `SG@anthem.com` / `UmbracoIsTheBest!` — full admin access to the Umbraco backoffice as Solomon Grundy.

---

## 5. RDP with the same credentials → user.txt

Port 3389 had been open since the initial scan, and the Umbraco credentials were tried there directly on the assumption of password reuse:

```bash
xfreerdp3 /v:10.112.128.123 /u:sg/p:'UmbracoIsTheBest!'
```

This worked — a full RDP session as `SG`, no exploitation of Umbraco needed at all. A text file on the desktop contained:

```
THM{N00T_NO0T}
```

---

## 6. Privilege escalation — file ownership on a backup folder

While enumerating the filesystem over the RDP session, I found a hidden backup folder containing `restore.txt`. It was not readable under the current permissions. Checking the file's owner showed `SG` was already listed as the owner, despite the ACL not granting `SG` read access — ownership always allows rewriting a file's own permissions regardless of the current ACL, so I granted myself read access and opened it:

```
ChangeMeBaby1MoreTime
```

---

## 7. RDP as Administrator → root.txt

```bash
xfreerdp3 /v:10.112.128.123 /u:administrator /p:'ChangeMeBaby1MoreTime'
```

Full Administrator desktop session. Desktop text file contained the final flag:

```
THM{Y0U_4R3_1337}
```

---

## 8. Flag summary

| Flag | Where |
|---|---|
| `THM{G!T_G00D}` | Sitewide search-bar placeholder text (visible via View Source on any page) |
| `THM{L0L_WH0_D15}` | `/authors/jane-doe/` — "Website" field |
| `THM{AN0TH3R_M3TA}` | `/archive/a-cheers-to-our-it-department/` — `og:description` meta tag |
| `THM{L0L_WH0_US3S_M3T4}` | `/archive/we-are-hiring/` — `og:description` meta tag |
| `THM{N00T_NO0T}` | `user.txt`, SG's desktop (via RDP) |
| `THM{Y0U_4R3_1337}` | `root.txt`, Administrator's desktop (via RDP) |

---

## 9. Full attack chain summary

```
nmap → only 80 (Umbraco blog) and 3389 (RDP) open
  └─ port 80: Umbraco CMS blog "Anthem.com"
       └─ View Source on every page → 4 flags (search placeholder, author bio,
            2x og:description meta tags), no auth needed
       └─ "cheers to IT" post's poem = "Solomon Grundy" nursery rhyme
            └─ admin identity: SG@anthem.com (matches JD@anthem.com pattern)
                 └─ password: first line of robots.txt, "UmbracoIsTheBest!"
                      └─ confirmed via Umbraco backoffice login
                           └─ same password reused for RDP (SG) → user.txt
                                └─ hidden backup folder → restore.txt, no read access
                                     but SG owns the file → grant self read access
                                          └─ plaintext Administrator password:
                                             "ChangeMeBaby1MoreTime"
                                               └─ RDP as Administrator → root.txt
```

---

## 10. Lessons learned

- Blog/CMS "flavor text" (author bios, poems, hiring posts) on these boxes is rarely just flavor — cross-reference every name, email, and quoted text against what could be a username or password.
- `robots.txt` isn't only for disallowed paths — always read the whole file; a "comment" at the top can be the password.
- `View Source` catches what the rendered page hides — meta tags and placeholder attributes are common flag/secret drops that a normal page view never shows.
- Password reuse between a web app admin account and the underlying Windows login is still, in 2026, a fully viable path from web access to a full desktop session — no exploit required.
- File *ownership* isn't the same as file *access*. A file's owner can always grant themselves permission to read it, even if the current ACL says no — worth checking the owner field on anything interesting you can see but can't open.
- "Backup" folders are where secrets go to be forgotten, not secured.
