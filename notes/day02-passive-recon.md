# Day 2: Passive Reconnaissance (whois and DNS)

**Environment:** Kali Linux, working directory `~/module02/lab/day02`
**Targets:** `example.com` and `nmap.org`. Only public lookups were made. No traffic was sent to the targets' own services beyond ordinary DNS queries.

## Objectives
Understand passive vs active reconnaissance, and gather domain and DNS information using public sources.

## Key concepts
- **Passive recon** collects information from public sources (whois, DNS, certificate logs, search engines) without probing the target's systems. It is low risk and hard for the target to detect.
- **Active recon** sends traffic to the target, such as port scans. It gives more detail but leaves traces and needs permission (Day 3).
- **Whois** shows the registrar, key dates and name servers for a domain. Personal details are often hidden by privacy services.
- **DNS records:** A/AAAA give IP addresses, MX shows mail servers, NS shows name servers, and TXT holds text entries such as email security settings (SPF).
- **Certificate transparency** logs are public records of issued certificates. They can reveal subdomains.

## Task 1: whois
Commands: `whois example.com | head -n 30` and `whois nmap.org | head -n 40`

| | example.com | nmap.org |
|---|---|---|
| Registered | 14 Aug 1995 | 18 Jan 1999 |
| Registry expiry | 13 Aug 2027 | 18 Jan 2032 |
| Registrar | IANA (reserved domain) | Dynadot Inc |
| Name servers | ELLIOTT and HERA (Cloudflare) | ns1 to ns5.linode.com |
| DNSSEC | Signed | Unsigned |
| Notes | Locked against transfer, update and delete | Registrant ID shown as REDACTED (privacy protection) |

![whois example.com](../screenshots/d02-1a-whois-example.png)
![whois nmap.org](../screenshots/d02-1b-whois-nmap.png)

## Task 2: DNS lookups
Commands: `nslookup example.com`, `host example.com`, `dig nmap.org MX +short`, `dig nmap.org NS +short`, `dig nmap.org TXT +short`

- `example.com` resolves to two IPv4 addresses (104.20.23.154 and 172.66.147.243) and two IPv6 addresses. The answers were marked non-authoritative, meaning they came from a resolver's cache.
- `host` reported "mail is handled by 0 .", a **null MX** record, which tells the world that the domain does not accept email.
- The mail servers for `nmap.org` are Google's (`ASPMX.L.GOOGLE.COM`, `ALT1` and `ALT2` ASPMX, `ASPMX2` and `ASPMX3.GOOGLEMAIL.COM`), so it uses Google for mail.
- The name servers for `nmap.org` are `ns1` to `ns5.linode.com`, matching the whois result.
- The TXT records include an **SPF** policy (`include:_spf.google.com`, ending in `~all`, a soft fail) and a Google site-verification token.

![nslookup](../screenshots/d02-2a-nslookup.png)
![host and DNS records](../screenshots/d02-2b-host-dns-records.png)

## Task 3: Reverse lookup and full dig output
Commands: `dig -x 8.8.8.8 +short` and `dig nmap.org`

- The reverse lookup turned 8.8.8.8 back into `dns.google.`
- The full `dig nmap.org` output shows status `NOERROR`, flags `qr rd ra`, one answer, and the **A record 50.116.1.184**. The TTL was 5 seconds, which is how long the answer may be cached. The query took 144 ms.
- The `SERVER` line shows which DNS server answered. It is covered in the screenshot because it is my local lab address.

![dig](../screenshots/d02-3-dig-reverse.png)

## Task 4: Certificate transparency
Search: `https://crt.sh/?q=nmap.org`

The log lists certificates issued for `nmap.org` and its subdomains. Names seen in the results were `nmap.org`, `www.nmap.org`, `svn.nmap.org`, `www.svn.nmap.org` and `issues.nmap.org`. The certificate authorities included Let's Encrypt, COMODO and GeoTrust (RapidSSL), with certificates dated from 2011 to 2020 in the part I captured.

![crt.sh](../screenshots/d02-4-crtsh.png)

## Summary table: nmap.org
| Item | Finding |
|---|---|
| Registrar | Dynadot Inc |
| Registered / expires | 18 Jan 1999 / 18 Jan 2032 |
| Name servers | ns1 to ns5.linode.com |
| DNSSEC | Unsigned |
| Mail servers | Google (ASPMX) |
| IP address (A record) | 50.116.1.184 |
| TXT records | SPF policy using Google, Google site verification |
| Subdomains seen | www, svn, www.svn, issues |

## What an attacker can learn, and what defenders should note
- Without sending any traffic to the site itself, I learned who hosts its DNS, that it uses Google for mail, its IP address, and several subdomains. This is the starting map for an attack.
- Subdomains such as `svn` and `issues` suggest internal tools that may be exposed. Defenders should check that old or unused subdomains are removed.
- The SPF soft fail (`~all`) accepts mail from unlisted servers but marks it suspicious. A hard fail (`-all`) is stricter.
- DNSSEC adds protection against forged DNS answers. It is signed for example.com and unsigned for nmap.org.
- Privacy protection on whois hides registrant details, which reduces what can be used for phishing.

## Problems and fixes
| Problem | Fix |
|---|---|
| Local DNS server address appeared in `nslookup` and `dig` output | Covered it in the screenshots before publishing |

## What I learned
A lot of useful information about a target is public. Passive recon is safe to practise, and it shows why organisations should limit what their DNS records and certificates reveal.
