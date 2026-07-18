# Anthem (TryHackMe) — How a Poem, a robots.txt, and Reused Passwords Handed Me a Windows Box

**Author:** Marwan Alsaifi
**Room:** [TryHackMe — Anthem](https://tryhackme.com/room/anthem)
**Target:** `10.112.128.123`
**Flags:** `THM{G!T_G00D}`, `THM{L0L_WH0_D15}`, `THM{AN0TH3R_M3TA}`, `THM{L0L_WH0_US3S_M3T4}`, `THM{N00T_NO0T}`, `THM{Y0U_4R3_1337}`

---

I went into "Anthem" expecting the usual Windows-box routine: find a web app, find an exploit, pop a shell, chain some privilege escalation, done. What I actually got was a box that rewards you for reading — the blog posts, the page source, even `robots.txt` — more than it rewards you for firing off exploit scripts. By the end I hadn't run a single exploit against this machine. I just... logged in. Twice.

## Step 1 — nmap, the usual opening move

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

Two ports, nothing else. Windows Server 2019 (build 17763), RDP wide open with a self-signed cert bearing the box's real hostname (`WIN-LU09299160F`), and a web server on 80 that identifies itself as `Microsoft HTTPAPI httpd 2.0` rather than plain IIS — worth a proper look rather than assuming it's a static page.

Two open ports and RDP staring right at me is basically an invitation: whatever's happening on port 80 is going to end with me trying to log into port 3389.

## Step 2 — the "Anthem.com" blog, and reading everything on it

Port 80 turned out to be an Umbraco CMS blog called "Anthem.com." I went through it the slow way — right-click → **View Source** on every page instead of just trusting what the browser rendered — and it paid off four separate times.

**`/archive/we-are-hiring/`** — a "we're hiring" post signed off with an email, `JD@anthem.com`, byline **Jane Doe**. Viewing source on this page turned up a flag sitting in the site's search-bar placeholder text — an element that's present in the header of *every* page on the site, not just this one:

```html
<input type="text" name="term" placeholder="Search...    THM{G!T_G00D}" />
```

**`/authors/jane-doe/`** — Jane's author bio page. Viewing source here showed her "Website" field is a flag, not a link:

```
THM{L0L_WH0_D15}
```

**`/archive/a-cheers-to-our-it-department/`** — viewing source turned up a second hidden flag, this time in the `<meta property="og:description">` tag — the thing that populates a link-preview card when the page gets shared, completely invisible on the rendered page:

```
THM{AN0TH3R_M3TA}
```

**`/archive/we-are-hiring/` (source, again)** — same trick, different post — another flag in that post's own `og:description` meta tag:

```
THM{L0L_WH0_US3S_M3T4}
```

Four flags in, zero authentication required, and I hadn't even gotten to the actual point of the box yet.

## Step 3 — the poem that wasn't just a poem

The post titled **"A cheers to our IT department"** is a tribute to "our beloved admin" who apparently saved the company by redesigning the website. It's written as a poem:

> *Born on a Monday, Christened on Tuesday, Married on Wednesday, Took ill on Thursday, Grew worse on Friday, Died on Saturday, Buried on Sunday. That was the end…*

That rang a bell, so I did what anyone would do — pasted it into Google. Turns out this is a real, centuries-old English nursery rhyme called **"Solomon Grundy."**

Put next to the "we-are-hiring" post's `JD@anthem.com` (Jane Doe), the pattern clicked immediately: the "beloved admin" being memorialized in verse is almost certainly named **Solomon Grundy**, and Anthem's email convention is first-initial-last-initial `@anthem.com`. So the admin account should be:

```
SG@anthem.com
```

## Step 4 — the password was sitting in robots.txt the whole time

Viewing source on `robots.txt` (`view-source:http://10.112.128.123/robots.txt`):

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

The very first line isn't a comment or a directive — `robots.txt` doesn't even have a comment syntax for a bare line like that. It's just... a password, dropped above the actual robots directives like someone pasted it there and forgot to delete it. Combined with the `SG@anthem.com` guess from the poem, I had a full credential pair before touching a single exploit.

## Step 5 — logging into Umbraco

```
http://10.112.128.123/umbraco#/umbraco
```

Username `SG@anthem.com`, password `UmbracoIsTheBest!` — straight into the Umbraco backoffice as an admin named Solomon Grundy. This is normally where a lot of write-ups go hunting for an authenticated RCE (Umbraco has a well-documented one via the XSLT visualizer). I didn't need it.

## Step 6 — the shortcut: just RDP in with the same password

Port 3389 had been open since the first nmap scan, and I had a username and password already. Web app credentials and Windows credentials are supposed to be different things — but on a box built around "people reuse things they shouldn't," it seemed worth trying:

```bash
xfreerdp3 /v:10.112.128.123 /u:sg /p:'UmbracoIsTheBest!'
```

It worked. Solomon Grundy's Umbraco password was *also* his Windows login password. No exploit chain, no payload — just a full graphical desktop session as `SG`.

On the desktop, a text file:

```
THM{N00T_NO0T}
```

## Step 7 — finding root the old-fashioned way: poking around the filesystem

I was logged in as a regular user, not an admin, so `Administrator`'s desktop wasn't going to just hand itself over. Rather than reach for an exploit, I did what you'd actually do sitting at a real desk: I started browsing.

Tucked away was a hidden backup folder containing a file called `restore.txt`. Windows initially refused to let me open it — permission denied. Checking the file's permissions showed **`SG` was listed as the owner**, even though the current access rules didn't grant `SG` read access. Being the owner of a file always lets you rewrite its own permissions, regardless of what the current ACL says — so I granted myself read access and opened it:

```
ChangeMeBaby1MoreTime
```

A plaintext password, filed away in a "backup" that someone clearly meant to restore from — someday, using the very obviously-not-changed default credential.

## Step 8 — RDP in again, this time as Administrator

```bash
xfreerdp3 /v:10.112.128.123 /u:administrator /p:'ChangeMeBaby1MoreTime'
```

Straight into an Administrator desktop session. And there it was:

```
THM{Y0U_4R3_1337}
```

## The whole chain, in one breath

```
nmap → only 80 (Umbraco blog) and 3389 (RDP) open
  └─ read the blog, View Source on every page → 4 flags:
       │    search-bar placeholder (sitewide), author bio "Website" field,
       │    and og:description meta tags on both blog posts — no auth needed
       └─ the "cheers to IT" post's poem = the "Solomon Grundy" nursery rhyme
            └─ admin identity: SG@anthem.com (matching JD@anthem.com pattern)
                 └─ password: the first line of robots.txt, "UmbracoIsTheBest!"
                      └─ Umbraco backoffice login confirms it
                           └─ same password also works over RDP (SG) → user.txt
                                └─ hidden backup folder, restore.txt, wrong permissions
                                     but SG owns the file → grant self read access
                                          └─ plaintext admin password:
                                             "ChangeMeBaby1MoreTime"
                                               └─ RDP as Administrator → root.txt
```

## What I took away from this one

- **Read before you exploit.** Every credential on this box came from content a human wrote — a poem, a hiring post, an author bio, a comment left in `robots.txt`. No fuzzing, no brute force, no CVE needed.
- **`View Source` is not optional.** Four of the six flags on this box were sitting in HTML attributes and meta tags that never render on the page. If you only ever look at what the browser shows you, you miss them entirely.
- **Password reuse is still, in 2026, a privilege escalation technique.** The web app admin's password being identical to his Windows password collapsed what could've been a whole separate exploitation phase into one `xfreerdp3` command.
- **File *ownership* isn't the same as file *access*.** `SG` couldn't read `restore.txt`, but being its owner meant he could always grant himself permission to. Worth checking who owns a file you can see but can't open — you may already have the right to fix that yourself.
- **"Backup" folders are where secrets go to be forgotten, not secured.** If a box has one, it's worth a look.
