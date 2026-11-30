# Linux, Security Tools & Reconnaissance Lab

Module 02 of my cybersecurity training. This repository holds my learning notes, lab commands, screenshots and findings for Linux fundamentals, reconnaissance, and essential security tools (Nmap, Wireshark, Burp Suite and OWASP ZAP).

**Author:** Muskan Fatima, BS Information Security, The Islamia University of Bahawalpur

## Safety and scope
- Active scanning and web testing are done only on virtual machines I own, on a private host-only network.
- The only public host I may scan lightly is `scanme.nmap.org`, which permits it. Everything else public is limited to passive lookups.
- IP addresses, MAC addresses and personal details are removed from screenshots before they are published.

## Lab environment
| Component | Details |
|---|---|
| Assessment machine | Kali Linux (VMware) |
| Target machine | Metasploitable 2 (intentionally vulnerable) |
| Network | Private host-only network |
| Tools | Nmap 7.95, Wireshark 4.6.6, Burp Suite Community, OWASP ZAP 2.17.0 |

## Repository structure
```
README.md
notes/          learning notes, one file per day
screenshots/    redacted lab screenshots
lab/            command outputs (sanitised)
report.md       controlled reconnaissance lab report (final deliverable)
```

## Progress
| Day | Topic | Status |
|---|---|---|
| 1 | Linux fundamentals: files, permissions, users, processes, logs | [Done](notes/day01-linux-fundamentals.md) |
| 2 | Passive reconnaissance: whois and DNS | [Done](notes/day02-passive-recon.md) |
| 3 | Active recon and enumeration with Nmap | [Done](notes/day03-active-recon-nmap.md) |
| 4 | Wireshark, Burp Suite and OWASP ZAP | [Done](notes/day04-wireshark-burp-zap.md), [findings report](lab/day04-findings-report.md) |
| 5 | Controlled reconnaissance lab report | [Done](report.md) |
