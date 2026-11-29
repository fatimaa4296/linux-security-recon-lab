# Day 3: Active Reconnaissance and Network Enumeration with Nmap

**Environment:** Kali Linux, working directory `~/module02/lab/day03`
**Target:** my own Metasploitable 2 virtual machine on the private lab network. IP and MAC addresses are covered in the screenshots (grey bars).

## Objectives
Understand active reconnaissance, and use Nmap for host discovery, port scanning, service and OS detection, and enumeration.

## Key concepts
- **Active recon** sends traffic to the target. It gives more detail than passive recon, but it leaves traces in logs and needs permission.
- **Stages:** host discovery, port scanning, service and version detection, OS detection, enumeration with scripts.
- **Common options:**

| Option | Purpose |
|---|---|
| `-sn` | Host discovery only, no port scan |
| `-sS` | SYN scan: sends only the first step of the TCP handshake (needs root) |
| `-p-` | Scan all 65535 ports |
| `-sV` | Detect service versions |
| `-O` | Guess the operating system |
| `-A` | Aggressive: versions, OS, default scripts and traceroute |
| `-T4` | Faster timing |
| `-oN file` | Save normal-text output |
| `--script` | Run Nmap scripts for enumeration |

- **Port states:** open (a service is listening), closed (reachable, nothing listening), filtered (a firewall blocks it).

## Task 1: Host discovery
Commands: `ping -c 4 <TARGET_IP>` and `nmap -sn <LAB_NETWORK>/24`

The ping got 4 of 4 replies with 0% loss. The discovery scan checked 256 addresses and found **5 hosts up** in 2.09 seconds. Four of them had VMware MAC addresses (VMware's own virtual network services and the target), and the fifth was my Kali machine, which has no MAC line because it is the scanner itself.

![Host discovery](../screenshots/d03-1-discovery.png)

## Task 2: Port scans
Commands: `nmap <TARGET_IP>` and `sudo nmap -sS -p- -T4 <TARGET_IP>`

| Scan | Open ports | Time |
|---|---|---|
| Default (top 1000 ports) | 23 | 0.51 s |
| SYN scan, all 65535 ports | 30 | 7.77 s |

The full scan found **7 extra open ports** that the default scan missed: 3632 (distccd), 6697 (ircs-u), 8787 (msgsrvr), and four high ports (33249, 43227, 51325 and 55703). The default scan only checks common ports, so a full scan can reveal services that are easy to miss.

![Default scan](../screenshots/d03-2a-default.png)
![All-ports scan](../screenshots/d03-2b-allports.png)

## Task 3: Service versions and OS
Command: `sudo nmap -sV -O <TARGET_IP>`

The scan identified the service on each open port, such as vsftpd 2.3.4, OpenSSH 4.7p1, ISC BIND 9.4.2, Apache httpd 2.2.8, Samba 3.X - 4.X, MySQL 5.0.51a, PostgreSQL 8.3.0 - 8.3.7, VNC (protocol 3.3) and Apache Tomcat/Coyote 1.1. The OS guess was **Linux 2.6.X (2.6.9 to 2.6.33)**, one network hop away. These versions are very old.

![Versions and OS](../screenshots/d03-3-version-os.png)

## Task 4: Aggressive scan
Command: `sudo nmap -A <TARGET_IP> -oN full.txt` (23.28 seconds, saved to `full.txt`)

Notable results from the default scripts:
- **FTP:** anonymous login is allowed (FTP code 230), and the control and data connections are plain text.
- **SSH:** host keys are a 1024-bit DSA key and a 2048-bit RSA key.
- **SMTP:** supports the obsolete **SSLv2** protocol with weak export-grade ciphers, and the certificate was valid only from 2010-03-17 to 2010-04-16, so it is long expired. PostgreSQL showed the same expired certificate.
- **Web:** the page title is "Metasploitable2 - Linux" on port 80 and "Apache Tomcat/5.5" on port 8180.
- **RPC and NFS:** `rpcinfo` listed NFS, mountd, nlockmgr and status, which explains the high ports found in the full scan.
- **MySQL:** the version and handshake details were visible without logging in.
- **VNC:** protocol 3.3 with VNC authentication.
- **IRC:** the script reported **version Unreal3.2.8.1**. Earlier, Nmap showed only "UnrealIRCd" with no version. This version matches the one affected by the backdoor CVE-2010-2075 from Module 01.
- **SMB:** message signing is disabled ("dangerous, but default"), and the host is identified as Unix (Samba 3.0.20-Debian).
- **Clock:** the target's clock was about 22 hours behind the scanner.
- **Traceroute:** one hop, meaning the target is on the same network.

![Aggressive scan, part 1](../screenshots/d03-4a-aggressive-1.png)
![Aggressive scan, part 2](../screenshots/d03-4b-aggressive-2.png)
![Aggressive scan, part 3](../screenshots/d03-4c-aggressive-3.png)

## Task 5: Enumeration scripts
| Command | Result | What it tells an attacker |
|---|---|---|
| `nmap --script ftp-anon -p 21 <TARGET_IP>` | Anonymous FTP login allowed (code 230) | Anyone can log in to the file server without credentials |
| `nmap --script http-title -p 80 <TARGET_IP>` | "Metasploitable2 - Linux" | Identifies the web application and the operating system |
| `nmap --script smb-os-discovery -p 445 <TARGET_IP>` | Unix (Samba 3.0.20-Debian), computer name metasploitable, domain localdomain | Reveals the exact Samba version and the host name |

![Scripts](../screenshots/d03-5-scripts.png)

## Task 6: One light scan of a public test host
Command: `nmap -F scanme.nmap.org` (the Nmap project's own test host, scanned once)

All 100 scanned ports returned no response and were reported as filtered, so the scan learned nothing about the services. This contrasts sharply with the lab target, which answered on 23 ports, because a filtered result usually means a firewall or network filter is dropping the probes.

![scanme.nmap.org](../screenshots/d03-6-scanme.png)

## Summary of findings
| Finding | Port | Why it matters |
|---|---|---|
| Anonymous FTP allowed, plain text, vsftpd 2.3.4 | 21 | No login needed, data is readable on the network, and this version has a known backdoor (CVE-2011-2523) |
| Telnet | 23 | Unencrypted remote login |
| Shell service labelled "Metasploitable root shell" | 1524 | A service that hands out shell access |
| UnrealIRCd 3.2.8.1 | 6667 | Version matches the known backdoor CVE-2010-2075 |
| SMTP with SSLv2 and expired certificate | 25 | Obsolete encryption and an invalid certificate |
| SMB message signing disabled, old Samba | 139, 445 | Open to tampering and known Samba weaknesses |
| Extra services on high ports (NFS-related, distccd) | 3632, 33249 and others | Only found by scanning all ports |
| Old OS (Linux 2.6.x) | n/a | No longer receives security fixes |

## Defensive takeaways
- Scan all ports, not just the common ones, to know what is really exposed.
- Remove or firewall services you do not need, and replace plain-text ones (FTP, Telnet) with encrypted ones (SFTP, SSH).
- Disable anonymous access and obsolete protocols such as SSLv2.
- Keep software and the operating system patched, since a version number is enough for an attacker to look up known flaws.

## Problems and fixes
| Problem | Fix |
|---|---|
| Typed the instruction text "then cd day03" into the `mkdir` command, which created extra folders named after those words | Run `ls` in `~/module02/lab` and remove the extras with `rmdir` |

## What I learned
Nmap goes from "which hosts are alive" to "which services run and which versions" in a few commands. The same output serves attackers and defenders: it is a checklist of what to fix.
