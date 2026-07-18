# Anthem (TryHackMe) — How a Poem, a robots.txt, and Reused Passwords Handed Me a Windows Box

**Author:** Marwan Alsaifi
**Room:** [TryHackMe — Anthem](https://tryhackme.com/room/anthem)
**Target:** `10.10.XXX.XXX`
**Flags:** `THM{REDACTED}`, `THM{REDACTED}`, `THM{REDACTED}`, `THM{REDACTED}`, `THM{REDACTED}`, `THM{REDACTED}`

---

I went into "Anthem" expecting the usual Windows-box routine: find a web app, find an exploit, pop a shell, chain some privilege escalation, done. What I actually got was a box that rewards you for reading — the blog posts, the page source, even `robots.txt` — more than it rewards you for firing off exploit scripts. By the end I hadn't run a single exploit against this machine. I just... logged in. Twice.

## Step 1 — nmap, the usual opening move

```bash
nmap -Pn -sV -sC -p- 10.10.XXX.XXX
```

```
PORT     STATE SERVICE       VERSION
80/tcp   open  http          Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| rdp-ntlm-info:
|   Target_Name: WIN-LU09299160F
|   NetBIOS_Computer_Name: WIN-LU09299160F
|   Product_Version: 10.0.17763
```

Two ports, nothing else. Windows Server 2019 (build 17763), RDP wide open, and a web server on 80 that identifies itself as `Microsoft HTTPAPI httpd 2.0` rather than plain IIS — worth a proper look rather than assuming it's a static page.

Two open ports and RDP staring right at me is basically an invitation: whatever's happening on port 80 is going to end with me trying to log into port 3389.

## Step 2 — the "Anthem.com" blog, and reading everything on it

Port 80 turned out to be an Umbraco CMS blog called "Anthem.com," running the Articulate blog theme. Two posts and one author bio page later, I had more than I expected.

**The obvious stuff — page content:**

- `/archive/we-are-hiring/` — a "we're hiring" post signed off with an email: `JD@anthem.com`, and the byline **Jane Doe**.
- `/authors/jane-doe/` — Jane's author bio page, which lists her "Website" field as a straight-up flag:

  ```
  THM{REDACTED}
  ```

  No login, no exploit — just a page nobody thought to hide.

**The stuff you only see in "View Source":**

This is where it got fun. I got in the habit of right-clicking → View Source (or `curl`-ing pages directly) instead of trusting what the browser rendered, and it paid off three separate times:

```bash
curl -s http://10.10.XXX.XXX/ | grep -o 'THM{[^}]*}'
```

The site's search box — the one in the header, present on *every page* — has this as its placeholder text:

```html
<input type="text" name="term" placeholder="Search...    THM{REDACTED}" />
```

Then, on both blog posts, the Open Graph `<meta property="og:description">` tag — the thing that populates the preview card when a link gets shared on social media, completely invisible on the rendered page — was doing double duty as a flag drop:

```bash
curl -s http://10.10.XXX.XXX/archive/a-cheers-to-our-it-department/ | grep -o 'THM{[^}]*}'
# THM{REDACTED}

curl -s http://10.10.XXX.XXX/archive/we-are-hiring/ | grep -o 'THM{[^}]*}'
# THM{REDACTED}
```

Four flags in, zero authentication required, and I hadn't even gotten to the actual point of the box yet.

## Step 3 — the poem that wasn't just a poem

The post titled **"A cheers to our IT department"** is a tribute to "our beloved admin" who apparently saved the company by redesigning the website. It's written as a poem:

> *Born on a Monday, Christened on Tuesday, Married on Wednesday, Took ill on Thursday, Grew worse on Friday, Died on Saturday, Buried on Sunday. That was the end…*

That rang a bell, so I did what anyone would do — pasted it into Google. Turns out this is a real, centuries-old English nursery rhyme called **"Solomon Grundy."** The post even lists an "Author" for the poem who isn't a blogger at all, but the actual historical folklorist credited with first publishing English nursery rhymes — a not-so-subtle nudge that the rhyme itself is the clue, not a red herring.

Put next to the "we-are-hiring" post's `JD@anthem.com` (Jane Doe), the pattern clicked immediately: the "beloved admin" being memorialized in verse is almost certainly named **Solomon Grundy**, and Anthem's email convention is first-initial-last-initial `@anthem.com`. So the admin account should be:

```
SG@anthem.com
```

## Step 4 — the password was sitting in robots.txt the whole time

I'd already pulled `robots.txt` early on, mostly out of habit:

```bash
curl -s http://10.10.XXX.XXX/robots.txt
```

```
[REDACTED_PASSWORD]

User-agent: *
Disallow: /bin/
Disallow: /config/
Disallow: /umbraco/
Disallow: /umbraco_client/
```

The very first line isn't a comment or a directive — `robots.txt` doesn't even have a comment syntax for a bare line like that. It's just... a password, dropped above the actual robots directives like someone pasted it there and forgot to delete it. Combined with the `SG@anthem.com` guess from the poem, I had a full credential pair before touching a single exploit.

## Step 5 — logging into Umbraco

```
http://10.10.XXX.XXX/umbraco
```

Username `SG@anthem.com`, password `[REDACTED_PASSWORD]` — straight into the Umbraco backoffice as an admin named Solomon Grundy. This is normally where a lot of write-ups go hunting for an authenticated RCE (Umbraco 7.x has a well-documented one via the XSLT visualizer). I didn't need it.

## Step 6 — the shortcut: just RDP in with the same password

Port 3389 had been open since the first nmap scan, and I had a username and password already. Web app credentials and Windows credentials are supposed to be different things — but on a box built around "people reuse things they shouldn't," it seemed worth five seconds to just try:

```bash
xfreerdp3 /v:10.10.XXX.XXX /u:sg /p:'[REDACTED_PASSWORD]'
```

It worked. Solomon Grundy's Umbraco password was *also* his Windows login password. No exploit chain, no payload, no privilege-escalation binary staged on the target — just a full graphical desktop session as `SG`.

On the desktop, sitting right there:

```
user.txt → THM{REDACTED}
```

## Step 7 — finding root the old-fashioned way: poking around in Explorer

I was logged in as a regular user, not an admin, so `Administrator`'s desktop wasn't going to just hand itself over. Rather than reach for a Potato-style exploit, I did what you'd actually do sitting at a real desk: I started browsing the filesystem.

Tucked away on the C: drive was a backup folder I wasn't supposed to notice, containing a file called `restore.txt`. Windows initially refused to let me read it — permission denied. But checking the file's Security properties (right-click → Properties → Security tab) showed something interesting: **`SG` was listed as the file's owner**, even though the current permissions didn't grant `SG` read access. Being the owner of a file always lets you rewrite its own permissions, regardless of what the current ACL says — so I:

1. Opened the file's **Properties → Security tab**
2. Clicked **Edit → Add**, typed `SG`, hit **Check Names** to resolve it
3. Granted myself **Read** access and clicked **Apply**

With that, `restore.txt` opened right up:

```
[REDACTED_PASSWORD]
```

A plaintext password, filed away in a "backup" that someone clearly meant to restore from — someday, using the very obviously-not-changed default credential.

## Step 8 — RDP in again, this time as Administrator

```bash
xfreerdp3 /v:10.10.XXX.XXX /u:administrator /p:'[REDACTED_PASSWORD]'
```

Straight into an Administrator desktop session. And there it was:

```
root.txt → THM{REDACTED}
```

## The whole chain, in one breath

```
nmap → only 80 (Umbraco blog) and 3389 (RDP) open
  └─ read the blog: a "we-are-hiring" post + a "poem" about the admin
       ├─ view-source on every page → 4 flags hidden in placeholder text
       │    and Open Graph meta tags, no auth needed
       └─ the poem = the "Solomon Grundy" nursery rhyme
            └─ admin identity: SG@anthem.com
                 └─ password: the first line of robots.txt, "[REDACTED_PASSWORD]"
                      └─ Umbraco backoffice login confirms it
                           └─ same password also works over RDP (SG) → user.txt
                                └─ backup folder, restore.txt, wrong permissions
                                     but SG owns the file → grant self read access
                                          └─ plaintext admin password:
                                             "[REDACTED_PASSWORD]"
                                               └─ RDP as Administrator → root.txt
```

## What I took away from this one

- **Read before you exploit.** Every credential on this box came from content a human wrote — a poem, a hiring post, an author bio, a comment left in `robots.txt`. No fuzzing, no brute force, no CVE needed.
- **`View Source` is not optional.** Three of the six flags on this box were sitting in HTML attributes and meta tags that never render on the page. If you only ever look at what the browser shows you, you miss them entirely.
- **Password reuse is still, in 2026, a privilege escalation technique.** The web app admin's password being identical to his Windows password collapsed what could've been a whole separate exploitation phase into one `xfreerdp3` command.
- **File *ownership* isn't the same as file *access*.** `SG` couldn't read `restore.txt`, but being its owner meant he could always grant himself permission to. Worth checking the Security tab / owner field on anything interesting you can see but can't open — you may already have the right to fix that yourself.
- **"Backup" folders are where secrets go to be forgotten, not secured.** If a box has one, it's worth a look.
