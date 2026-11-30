# Day 4: Wireshark, Burp Suite and OWASP ZAP

**Environment:** Kali Linux, working directory `~/module02/lab/day04`
**Target:** my own Metasploitable 2 virtual machine (DVWA at `/dvwa/` and Mutillidae at `/mutillidae/`). IP addresses and session cookie values are covered in the screenshots (grey bars).

## Objectives
Learn to capture and read network traffic with Wireshark, intercept and inspect web requests with Burp Suite, and run an automated web scan with OWASP ZAP, all against my own lab target.

## Key concepts
- **Wireshark** captures packets on an interface. Display filters narrow the view, for example `icmp`, `dns` and `http.request.method == "POST"`. Plain-text protocols such as HTTP expose their contents to anyone who can see the traffic, which is why HTTPS exists.
- **Burp Suite** is an intercepting web proxy. The browser sends requests through it (listener on port 8080), so each request can be read, changed, forwarded or replayed. HTTP history keeps a log of everything that passed through.
- **OWASP ZAP** is a web application scanner. A spider finds pages, passive checks read the responses, and the active scanner sends test payloads. Findings are alerts with a risk level (High, Medium, Low, Informational) and a confidence level.
- **Cookies and headers:** a session cookie identifies a logged-in user. The `HttpOnly`, `Secure` and `SameSite` flags limit how it can be stolen or misused. Response headers such as `Server` and `X-Powered-By` reveal software versions.
- **Safety:** all testing was done only on my own lab VM.

## Task 0: Setup and baseline checks
Commands: `ping -c 4 <TARGET_IP>` and `curl -I http://<TARGET_IP>/dvwa/`

- The ping got 4 of 4 replies with 0% loss.
- DVWA loaded in Firefox and I was logged in as `admin`. The page footer showed **Security Level: high** and **PHPIDS: disabled**.
- `curl -I` returned `302 Found` with `Location: login.php`, because I was not logged in. The headers revealed `Server: Apache/2.2.8 (Ubuntu) DAV/2` and `X-Powered-By: PHP/5.2.4-2ubuntu5.10`. The `Expires` date was in 1981 and `Cache-Control: no-store` was set, which tells browsers not to cache the page. The `PHPSESSID` cookie was set with only `path=/`.

![DVWA home](../screenshots/d04-0a-dvwa-home.png)
![curl headers](../screenshots/d04-0b-curl-headers.png)

## Task 1: Wireshark capture of ping and DNS
I started a capture on `eth0`, ran `ping -c 4 <TARGET_IP>` and `nslookup example.com`, then stopped the capture.

![Commands](../screenshots/d04-1a-ping-dns-commands.png)

- **Filter `icmp`:** packets 43 to 50 show four echo requests and four echo replies (sequence numbers 1 to 4). Each packet was 98 bytes with TTL 64, and each reply arrived a few milliseconds after its request.
- **Filter `dns`:** packets 55 to 58 show the A and AAAA queries for `example.com` sent to the local DNS server, and the responses with the IPv4 addresses 104.20.23.154 and 172.66.147.243 and the IPv6 addresses 2606:4700:10::ac42:93f3 and 2606:4700:10::6814:179a.

![Wireshark ICMP](../screenshots/d04-1b-wireshark-icmp.png)
![Wireshark DNS](../screenshots/d04-1c-wireshark-dns.png)

## Task 2: Capturing a plain-text login
I started a new capture and sent a login to DVWA from the terminal:

```
URL=http://<TARGET_IP>/dvwa/login.php
curl -i -d "username=admin&password=password&Login=Login" "$URL"
```

- The response was `302 Found` with `Location: index.php`, meaning the login worked. Before logging in, the redirect pointed to `login.php`. The response also set a new `PHPSESSID` cookie and `security=high`.
- In Wireshark, the filter `http.request.method == "POST"` showed packet 4: `POST /dvwa/login.php HTTP/1.1 (application/x-www-form-urlencoded)`, 272 bytes.
- Because this is plain HTTP, the form body (username and password) travels unencrypted and can be read by anyone who can capture the traffic. The DVWA credentials are the well-known default lab ones. HTTPS would encrypt this request.

![curl login](../screenshots/d04-2a-curl-login.png)
![Wireshark POST](../screenshots/d04-2b-wireshark-post.png)

## Task 3: Burp Suite
I used Burp's built-in browser with Intercept turned on, and browsed to the DVWA login page.

- **Intercepted request:** `GET /dvwa/login.php`. The headers showed the Host, the browser's User-Agent (Chrome on Linux), the accepted content types, and a `Cookie` header containing `security=high` and a `PHPSESSID` (covered in the screenshot). This shows how much a browser reveals with every request.
- **HTTP history** logged the whole session through the proxy on port 8080:

| Request | Status | Notes |
|---|---|---|
| `GET /dvwa/` | 302 | Redirect to the login page |
| `GET /dvwa/login.php` | 200 | Login page, title "Damn Vulnerable Web App" |
| `POST /dvwa/login.php` | 302 | The login, marked as having parameters |
| `GET /dvwa/index.php` | 200 | The logged-in home page |

![Burp intercept](../screenshots/d04-3a-burp-intercept.png)
![Burp HTTP history](../screenshots/d04-3b-burp-history.png)

## Task 4: OWASP ZAP (version 2.17.0)

### Problem: disk full
My first attempt, the command-line scan `zaproxy -cmd -quickurl http://<TARGET_IP>/mutillidae/ -quickout zap-report.html`, failed. ZAP could not write its log and reported `java.io.IOException: No space left on device`.

I freed space with `sudo apt autoremove -y` (removed 20 packages, 84.4 MB) and `sudo journalctl --vacuum-size=50M` (23.7 MB). Afterwards `df -h /` still showed the 19 GB root disk at **98% used with only 491 MB available**. The scan worked from the graphical interface, but the disk is nearly full, so the virtual disk should be expanded before further work.

![ZAP command error](../screenshots/d04-4a-zap-command-error.png)
![Disk space](../screenshots/d04-5-disk-space.png)

### Automated scan
I ran an Automated Scan against `http://<TARGET_IP>/mutillidae/` (traditional spider, then active scan). At the time of the screenshots ZAP had found **20 alert types: 1 High, 5 Medium, 8 Low and 6 Informational**. The active scan had sent 114 requests when captured, and its responses were slow, about 15 seconds each.

![ZAP alerts list](../screenshots/d04-4b-zap-alerts-list.png)
![ZAP active scan](../screenshots/d04-4c-zap-active-scan.png)

| Risk | Alerts |
|---|---|
| High (1) | Path Traversal (name truncated in the screenshot, not examined in detail) |
| Medium (5) | Absence of Anti-CSRF Tokens; Application Error Disclosure; Content Security Policy (CSP) Header Not Set; Missing Anti-clickjacking Header; Vulnerable JS Library |
| Low (8) | Cookie No HttpOnly Flag; Cookie without SameSite Attribute; In Page Banner Information Leak; Information Disclosure - Debug Error Messages; Private IP Disclosure; Server Leaks Information via "X-Powered-By"; Server Leaks Version Information via "Server" header; X-Content-Type-Options Header Missing |
| Informational (6) | Authentication Request Identified; Information Disclosure - Sensitive Information in URL; Information Disclosure - Suspicious Comments; Modern Web Application; Session Management Response Identified; User Controllable HTML Element Attribute (Potential XSS) |

### Three alerts examined
**1. Absence of Anti-CSRF Tokens (Medium, confidence Low, CWE-352).** The login form on `index.php?page=login.php` uses `method="post"` and has no anti-CSRF token. ZAP checked for common token names and found none. Without a token, an attacker's page could make a logged-in user's browser send a forged request. *Fix:* add per-session anti-CSRF tokens, for example with a vetted library such as OWASP CSRFGuard.

**2. Application Error Disclosure (Medium, confidence Medium, CWE-550).** The page `captured-data.php` printed a database error, `Table 'metasploit.captured_data' doesn't exist`, along with the file path `/var/www/mutillidae/captured-data.php`. This reveals internal paths and database names. *Fix:* show a generic error page to users and log the details on the server.

**3. Cookie No HttpOnly Flag (Low, confidence Medium, CWE-1004).** The `PHPSESSID` session cookie was set without `HttpOnly`, so JavaScript on the page can read it, and a script injection could steal the session. This matches what I saw earlier with `curl` and Burp. *Fix:* set `HttpOnly` (and `Secure` and `SameSite`) on all session cookies.

![ZAP CSRF](../screenshots/d04-4d-zap-csrf.png)
![ZAP error disclosure](../screenshots/d04-4e-zap-error-disclosure.png)
![ZAP HttpOnly](../screenshots/d04-4f-zap-httponly.png)

The server-leak alerts also match the `Server` and `X-Powered-By` headers I read manually with `curl -I`, so ZAP confirmed what I found by hand.

## Not captured
I did not capture a Wireshark "Follow TCP Stream" view or a Burp Repeater replay, so those steps are not documented here.

## Defensive takeaways
- Use HTTPS so logins and cookies are encrypted in transit.
- Set `HttpOnly`, `Secure` and `SameSite` on session cookies.
- Add anti-CSRF tokens to forms.
- Hide version banners (`Server`, `X-Powered-By`) and use custom error pages.
- Add security headers: Content-Security-Policy, X-Frame-Options (or a frame-ancestors policy) and X-Content-Type-Options.
- Scanners give leads, not proof. Alerts with low confidence need checking by hand.

## Problems and fixes
| Problem | Fix |
|---|---|
| `curl` login failed: URL and command ended up on separate lines | Stored the address in a variable (`URL=...`) and used `"$URL"` |
| ZAP failed with "No space left on device" | Freed space with `apt autoremove` and `journalctl --vacuum-size`, then used the graphical scan. Disk still 98% full, so expand it |
| ZAP showed an add-ons update window | Closed it without updating, to avoid large downloads on a nearly full disk |

## What I learned
Wireshark shows what travels over the network, Burp shows exactly what a browser sends to a web app, and ZAP checks the app automatically. Each reveals something different, and together they show why encryption, secure cookies and careful error handling matter.
