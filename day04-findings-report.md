# Day 4 Findings Report: Web Traffic and Web Application Assessment

**Author:** Muskan Fatima | **Date:** 29 November 2026
**Target:** my own Metasploitable 2 lab VM (DVWA and Mutillidae web applications)
**Tools:** Wireshark 4.6.6, Burp Suite Community 2026.10.1, OWASP ZAP 2.17.0, curl

## 1. Scope and method
All testing was done on a virtual machine I own, on a private lab network. I captured traffic with Wireshark, intercepted a login with Burp Suite, and ran ZAP's automated scan (spider, passive and active checks) against the Mutillidae application. IP addresses and session cookie values are removed from the evidence screenshots. Exploitation was not attempted.

## 2. Summary
ZAP reported **20 alert types: 1 High, 5 Medium, 8 Low and 6 Informational**. Wireshark and Burp confirmed that the DVWA login is sent over unencrypted HTTP, and that the web server and PHP versions are visible in every response.

## 3. Findings
| # | Finding | Evidence | Risk | Recommended fix |
|---|---|---|---|---|
| 1 | Login sent over unencrypted HTTP | Wireshark packet 4: `POST /dvwa/login.php`; `curl` login returned 302 to `index.php` | High impact if used on a real network (not scored by a tool) | Serve the application over HTTPS only |
| 2 | Path Traversal (alert name truncated) | Counted as the 1 High alert in ZAP | High (ZAP) | Not examined in detail. Validate and restrict file paths, then confirm manually |
| 3 | Absence of Anti-CSRF Tokens | Login form on `index.php?page=login.php`, no token found | Medium (confidence Low) | Add anti-CSRF tokens |
| 4 | Application Error Disclosure | Database error and file path shown on `captured-data.php` | Medium (confidence Medium) | Use generic error pages and log details server-side |
| 5 | Missing security headers | ZAP: no Content-Security-Policy, no anti-clickjacking header, no X-Content-Type-Options | Medium / Low | Add the headers |
| 6 | Vulnerable JavaScript library | ZAP alert | Medium | Update the library |
| 7 | Session cookie without HttpOnly (and without SameSite) | `PHPSESSID` in `curl`, Burp and ZAP | Low | Set HttpOnly, Secure and SameSite |
| 8 | Software versions disclosed | `Server: Apache/2.2.8 (Ubuntu)` and `X-Powered-By: PHP/5.2.4-2ubuntu5.10` | Low | Hide version banners and update the software |
| 9 | Internal information leaks | Private IP disclosure, debug messages, suspicious comments | Low / Informational | Remove from production pages |

## 4. Observations from the lab
- DVWA was running at Security Level "high" with PHPIDS disabled.
- A HTML comment in a Mutillidae response discussed the database password, the kind of leftover that the "Suspicious Comments" alert is designed to flag.
- ZAP's active scan responses were slow, about 15 seconds each, so the scan took a long time.

## 5. Limitations
- Scanner alerts are leads. The Anti-CSRF alert has low confidence, and the Path Traversal alert was not examined.
- The Wireshark "Follow TCP Stream" view and a Burp Repeater replay were not captured.
- ZAP's first command-line run failed because the disk was full. The disk is still at 98% and should be expanded.

## 6. Recommendations
1. Use HTTPS for all logins and session cookies.
2. Set HttpOnly, Secure and SameSite on cookies.
3. Add anti-CSRF tokens and security headers.
4. Remove version banners, debug output and developer comments.
5. Keep software updated, since these versions are very old.
6. Review the High alert and any low-confidence alert manually before drawing conclusions.

Detailed notes and screenshots: [`notes/day04-wireshark-burp-zap.md`](../notes/day04-wireshark-burp-zap.md).
