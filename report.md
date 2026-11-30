# Controlled Reconnaissance Lab Report

**Module 02: Linux, Security Tools & Reconnaissance**
**Author:** Muskan Fatima, BS Information Security, The Islamia University of Bahawalpur
**Lab work performed:** 29 November 2026 | **Report compiled:** 30 November 2026

## 1. Executive summary
This report documents a controlled reconnaissance exercise carried out in a private virtual lab. Using Linux fundamentals, passive reconnaissance, Nmap, Wireshark, Burp Suite and OWASP ZAP, I mapped and assessed a deliberately vulnerable target (Metasploitable 2) that I own.

The main result is that the target exposes a very large attack surface: **23 open ports** in a default scan and **30** in a full-port scan, running **very old software** (Linux 2.6.x, Apache 2.2.8, PHP 5.2.4, OpenSSH 4.7p1). Several services are known to be dangerous, including a backdoored FTP server (vsftpd 2.3.4), a trojaned IRC server (UnrealIRCd 3.2.8.1) and a service that gives a root shell on port 1524. The web applications showed 20 ZAP alert types (1 High, 5 Medium, 8 Low, 6 Informational), and a web login travelled over unencrypted HTTP.

All findings come from discovery, version identification and scanning. No exploitation was performed.

## 2. Scope and rules of engagement
| Item | Detail |
|---|---|
| In scope | My own Metasploitable 2 virtual machine and the web applications on it (DVWA, Mutillidae) |
| Network | Private virtual lab network, isolated from other systems |
| Passive lookups | Public domains `example.com` and `nmap.org`, using public information only |
| Light active scan of a public host | One `nmap -F` scan of `scanme.nmap.org`, which the Nmap project provides for testing |
| Out of scope | Every other host, exploitation, and denial-of-service testing |

Active scanning and web testing were performed only on systems I own. IP addresses, MAC addresses and session cookie values are removed from the screenshots in this repository.

## 3. Lab environment
| Component | Details |
|---|---|
| Assessment machine | Kali Linux (VMware), Nmap 7.95, Wireshark 4.6.6, Burp Suite Community 2026.10.1, OWASP ZAP 2.17.0 |
| Target | Metasploitable 2 (Linux 2.6.x), with DVWA and Mutillidae |

## 4. Methodology
1. **Linux fundamentals:** prepare the environment and understand permissions, users, processes and logs.
2. **Passive reconnaissance:** collect public information with whois, DNS queries and certificate transparency logs, without touching the target's systems.
3. **Active reconnaissance:** discover hosts, scan ports, detect services, versions and the operating system with Nmap, and enumerate services with scripts.
4. **Traffic and web analysis:** capture traffic with Wireshark, inspect a login with Burp Suite, and scan the web applications with ZAP.
5. **Analysis:** consolidate the findings, rate them, and recommend fixes.

## 5. Results by phase

### 5.1 Linux fundamentals
I worked through files and directories, permissions, users and groups, processes and logs. Key observations:
- A new script could not run until `chmod u+x` added the execute permission. `chmod 600` made a file readable only by its owner.
- `/etc/shadow` is `-rw-r-----` (owner root, group shadow), so reading it as a normal user was refused, which is least privilege at work.
- The journal records every `sudo` command with the user, terminal, directory and exact command, which provides accountability.
- My account has full `sudo` rights, which is convenient in a lab but would break least privilege in production.

![Permissions](screenshots/d01-2-permissions.png)

Details: [`notes/day01-linux-fundamentals.md`](notes/day01-linux-fundamentals.md)

### 5.2 Passive reconnaissance
Using only public sources, I gathered the following without sending traffic to the targets' services.

| Item | example.com | nmap.org |
|---|---|---|
| Registrar | IANA (reserved) | Dynadot Inc |
| Registered / expires | 1995 / 2027 | 1999 / 2032 |
| Name servers | Cloudflare | Linode (ns1 to ns5) |
| DNSSEC | Signed | Unsigned |
| Mail | Null MX (accepts no mail) | Google |
| Other | | SPF policy `~all` (soft fail), Google site verification |

Certificate transparency logs for `nmap.org` revealed the subdomains `www`, `svn`, `www.svn` and `issues`. The DNS and certificate data alone give an attacker a map of a target's infrastructure before any scan.

![whois](screenshots/d02-1b-whois-nmap.png)
![DNS records](screenshots/d02-2b-host-dns-records.png)
![Certificate logs](screenshots/d02-4-crtsh.png)

Details: [`notes/day02-passive-recon.md`](notes/day02-passive-recon.md)

### 5.3 Active reconnaissance and enumeration
| Step | Result |
|---|---|
| Host discovery | 5 of 256 addresses up in 2.09 seconds |
| Default scan (top 1000 ports) | 23 open ports |
| Full SYN scan (all 65535 ports) | 30 open ports, so 7 extra services were missed by the default scan (3632 distccd, 6697 ircs-u, 8787 msgsrvr, and four high ports) |
| Version and OS detection | Linux 2.6.9 to 2.6.33; vsftpd 2.3.4, OpenSSH 4.7p1, ISC BIND 9.4.2, Apache 2.2.8, Samba 3.0.20, MySQL 5.0.51a, PostgreSQL 8.3.x, VNC 3.3, Tomcat/Coyote 1.1 |
| Aggressive scan (`-A`) | Anonymous FTP allowed; SMTP supports SSLv2 with weak export ciphers; SMTP and PostgreSQL certificates expired in 2010; IRC reports Unreal3.2.8.1; SMB message signing disabled |
| Enumeration scripts | FTP anonymous login allowed; web title "Metasploitable2 - Linux"; Samba identified as Unix (Samba 3.0.20-Debian) |
| `scanme.nmap.org` (one light scan) | All 100 scanned ports filtered, so nothing was learned about its services |

![Host discovery](screenshots/d03-1-discovery.png)
![All-ports scan](screenshots/d03-2b-allports.png)
![Versions and OS](screenshots/d03-3-version-os.png)

Details: [`notes/day03-active-recon-nmap.md`](notes/day03-active-recon-nmap.md)

### 5.4 Traffic and web application analysis
- **Wireshark:** captured 4 ICMP echo requests and replies, and DNS A and AAAA queries and answers for `example.com`. A DVWA login appeared as `POST /dvwa/login.php` over **plain HTTP**, so credentials would be readable by anyone on the network path.
- **Burp Suite:** intercepted a request to the login page and showed its headers and cookies. HTTP history logged the whole login sequence (302 to the login page, 200 login page, 302 after the POST, 200 home page).
- **OWASP ZAP:** an automated scan of Mutillidae found **20 alert types (1 High, 5 Medium, 8 Low, 6 Informational)**. Three were examined: missing anti-CSRF tokens, a database error that exposed a file path, and a session cookie without the `HttpOnly` flag.
- **Server headers** read by hand matched ZAP's server-leak alerts: `Apache/2.2.8` and `PHP/5.2.4-2ubuntu5.10`.

![Wireshark POST](screenshots/d04-2b-wireshark-post.png)
![Burp history](screenshots/d04-3b-burp-history.png)
![ZAP alerts](screenshots/d04-4b-zap-alerts-list.png)

Details: [`notes/day04-wireshark-burp-zap.md`](notes/day04-wireshark-burp-zap.md) and [`lab/day04-findings-report.md`](lab/day04-findings-report.md)

## 6. Consolidated findings
Ratings use CVSS where a published score exists. Other ratings are my own judgement.

| # | Finding | Evidence | Rating | Fix |
|---|---|---|---|---|
| 1 | Backdoored vsftpd 2.3.4 on port 21 | `nmap -sV`; NVD entry CVE-2011-2523 | CVSS 3.1: **9.8 Critical** | Remove or reinstall from a verified source; use SFTP |
| 2 | Trojaned UnrealIRCd 3.2.8.1 on port 6667 | Nmap `irc-info` version; backdoor script confirmed it; NVD entry CVE-2010-2075 | CVSS 2.0: **7.5 High** | Reinstall from a verified source or remove IRC |
| 3 | Service labelled "Metasploitable root shell" on port 1524 | `nmap -sV` | High (my assessment) | Disable the service |
| 4 | Anonymous FTP login allowed, plain-text FTP | `ftp-anon` script, `-A` scan | High (my assessment) | Disable anonymous access; use SFTP |
| 5 | Telnet exposed on port 23 | Port scan | High (my assessment) | Replace with SSH |
| 6 | Logins sent over unencrypted HTTP | Wireshark POST packet | High (my assessment) | Use HTTPS only |
| 7 | SSLv2 with weak export ciphers; expired certificates (SMTP, PostgreSQL) | `-A` scan | Medium (my assessment) | Disable SSLv2; issue valid certificates |
| 8 | SMB message signing disabled; old Samba | `-A` scan | Medium (my assessment) | Enable signing; update Samba |
| 9 | Very large attack surface: 23 ports by default, 30 in total, including databases, VNC, NFS and RPC | Default and full scans | Medium (my assessment) | Close or firewall unneeded services |
| 10 | Outdated software and operating system (Linux 2.6.x, Apache 2.2.8, PHP 5.2.4, OpenSSH 4.7p1, BIND 9.4.2) | Version detection, headers | High (my assessment) | Update or replace; remove unsupported software |
| 11 | Web application weaknesses: Path Traversal (High, not examined in detail), missing anti-CSRF tokens, error disclosure, missing security headers, vulnerable JS library | ZAP | 1 High, 5 Medium (ZAP) | Fix per the Day 4 report; verify the High alert manually |
| 12 | Information leakage: version banners, session cookies without HttpOnly/SameSite, debug output | `curl`, Burp, ZAP | Low (ZAP) | Hide banners; set cookie flags; custom error pages |

## 7. Recommendations (priority order)
1. **Remove or replace the compromised and dangerous services:** vsftpd 2.3.4, UnrealIRCd 3.2.8.1 and the port 1524 shell.
2. **Retire plain-text services:** replace FTP and Telnet with SFTP and SSH, and serve all web traffic over HTTPS.
3. **Reduce the attack surface:** run only the services that are needed, and firewall the rest. Do not expose databases, VNC, NFS or RPC.
4. **Patch and upgrade:** move off unsupported software and operating systems.
5. **Harden the web applications:** anti-CSRF tokens, security headers, secure cookie flags, generic error pages, no version banners.
6. **Fix encryption:** disable SSLv2 and replace expired certificates.
7. **Scan all ports regularly,** because the default scan missed seven services.

## 8. Limitations
- The target is deliberately vulnerable, so these findings show what reconnaissance can reveal, not the state of a real system.
- Scanner results are leads and some need manual confirmation. The Path Traversal alert and the low-confidence CSRF alert were not verified.
- The Wireshark "Follow TCP Stream" view and a Burp Repeater replay were not captured.
- During Day 4 the lab VM's disk reached 98% usage, which broke a command-line ZAP run. The graphical scan completed afterwards.
- Passive lookups of public domains are informational and are not vulnerabilities of those domains.

## 9. Conclusion
Reconnaissance turned a single IP address into a detailed picture of a system: its network position, every open service, software versions, and the weaknesses in its web applications. The same steps help attackers and defenders, and the defender's advantage is to run them first, fix what they find, and keep the attack surface small.

## 10. Appendix: commands used
| Phase | Commands |
|---|---|
| Linux | `ls -la`, `chmod`, `id`, `ps aux`, `kill`, `systemctl status`, `journalctl` |
| Passive | `whois`, `nslookup`, `host`, `dig` (A, MX, NS, TXT, reverse), crt.sh |
| Active | `nmap -sn`, `nmap`, `nmap -sS -p- -T4`, `nmap -sV -O`, `nmap -A -oN`, `nmap --script ftp-anon,http-title,smb-os-discovery`, `nmap -F scanme.nmap.org` |
| Traffic and web | Wireshark filters `icmp`, `dns`, `http.request.method == "POST"`; `curl -I`, `curl -i -d`; Burp Suite intercept and HTTP history; ZAP Automated Scan |
