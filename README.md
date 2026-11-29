**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# OSINT Tools List

An OSINT toolkit organized by **what you are investigating**, with what each tool genuinely reveals and where it stops. Legal note: everything here uses public data. Know your jurisdiction, never touch systems or accounts you are not authorized to, and respect platform terms.

> Verified list. Tools change fast - a tool that is unmaintained is marked, not hidden.

## Principles before tools

1. **Passive first.** Search engines, certificates, archives. Active probing leaves traces on the target.
2. **Corroborate.** One source is a lead, two independent sources is a finding.
3. **Log as you go.** Date, URL, what you saw, archive link. Evidence you cannot reproduce is an anecdote.
4. **Separate collection from analysis.** Do not decide the story while gathering.

## Domains and infrastructure

| Tool | Reveals | Limits |
|------|---------|--------|
| crt.sh | every TLS certificate issued for a domain, so hidden subdomains | only names that got certificates; wildcards hide detail |
| SecurityTrails / DNSDumpster | historical DNS, subdomains, related domains | best data is paid; free tiers are rate limited |
| `whois` / RDAP | registrar, creation date, name servers | most registrants are privacy-protected; creation date is still gold |
| Shodan / Censys | internet-exposed services, banners, certificates | snapshot in time; shows exposure, not intent |
| urlscan.io | what a URL loads, screenshot, requests, redirects | submitted scans can be public - do not scan sensitive URLs |
| Wayback Machine / archive.today | past versions of pages | not everything is archived; robots rules apply |
| `dig`, `host` | live records (A, MX, TXT, NS) | TXT records leak SaaS vendors (SPF, verification tokens) |

## Email addresses

| Tool | Reveals | Limits |
|------|---------|--------|
| Have I Been Pwned | which breaches include an address | existence of a breach, not the password |
| holehe / similar | which services an email is registered on | noisy, some checks trigger notifications to the owner |
| Hunter / email pattern tools | company email format | guesses; verify before trusting |
| Gravatar lookup | avatar/profile linked to an email hash | only if the owner used Gravatar |
| MX + SPF/DMARC check | whether a domain is real and who handles its mail | says nothing about the individual mailbox |

## People and social

| Tool | Reveals | Limits |
|------|---------|--------|
| Sherlock / Maigret | username presence across hundreds of sites | same username is not same person; false positives are common |
| Google dorks (`site:`, `intext:`, `filetype:`) | indexed documents and mentions | only what is indexed; results are personalized |
| GitHub search + commit emails | real names/emails in commits, repo activity | users can set noreply addresses |
| LinkedIn / company pages (manual) | roles, employer, network | do not automate: terms of service |
| Reverse username on forums | interests, writing style, timeline | style matching is suggestive, never proof |

## Images and media

| Tool | Reveals | Limits |
|------|---------|--------|
| Google Lens, TinEye, Yandex Images | where else an image appears; earliest copy | AI-generated or cropped images defeat matching |
| ExifTool | camera, GPS, timestamps in metadata | most platforms strip EXIF on upload |
| InVID-WeVerify | video keyframes and reverse search | needs manual judgment |
| SunCalc + landmarks | time of day and location from shadows | needs clear shadows and reference points |
| FotoForensics (ELA) | possible edited regions | error-level analysis is a hint, not proof |

## Starter workflows (concrete sequences)

### 1. Verify an email address is real and who is behind it
1. Syntax + domain: `dig MX example.com +short` - no MX, no mailbox.
2. Domain age: `whois example.com | grep -i creat` - a domain created last week claiming a ten-year company is a flag.
3. Breach presence: Have I Been Pwned (an old, widely leaked address belongs to a real person or a long-lived alias).
4. Gravatar hash: `echo -n "name@example.com" | md5sum` then check `gravatar.com/<hash>`.
5. Corroborate with a username search on the local part. Record each step with date and URL.

### 2. Investigate a suspicious domain
1. `whois` + RDAP: creation date, registrar, name servers.
2. `crt.sh/?q=%25.domain.tld`: sibling subdomains and certificate timeline (a certificate issued today for a "bank" is a red flag).
3. urlscan.io (private scan): redirects, third-party loads, screenshot.
4. `dig ANY` / TXT records: mail setup and third-party services.
5. Shodan the resolved IP: what else lives there (shared hosting vs dedicated).
6. Wayback: did it exist before? Check for the lookalike: `dnstwist domain.tld` lists typosquats.
7. Verdict: domain age + certificate age + hosting reputation + content copy of a legitimate brand.

### 3. Assess a person's public footprint (authorized: yourself, a client, an HR check with consent)
1. Search the name in quotes + city/employer. Collect, do not assume identity.
2. Username sweep with Sherlock on handles found. Reject matches that do not share content/avatar/bio.
3. GitHub/GitLab: repos, commit emails, activity timezone.
4. Check breach exposure of the known emails.
5. Output a risk summary: what is exposed, what an attacker could pivot from. This is the defensive use of OSINT.

### 4. Image provenance
1. Run Lens, TinEye and Yandex on the full image and on crops of distinctive objects.
2. Sort results oldest first. The earliest appearance is the lead.
3. ExifTool for metadata (usually stripped, check anyway).
4. For claimed locations: landmarks, signs, shadows, vegetation. Confirm on satellite imagery.
5. Archive everything before the page disappears.

### 5. Map an organization's exposed infrastructure (your own, or in-scope)
1. Seed domain -> crt.sh subdomains -> resolve all -> unique IPs.
2. Shodan/Censys on each IP and on the TLS certificate fingerprint for shadow assets.
3. Check for exposed admin panels, old versions, forgotten staging hosts.
4. Cross-check with DNS history for decommissioned hosts still resolving.
5. Report by severity. Pair with continuous visibility on your own endpoints: [Wiretap](https://github.com/aixisstudio/Wiretap) shows what your own machines actually connect to.

## Staying out of trouble

- Authorization first: scoping and permission matter more than any tool.
- Do not log in with fake identities to bypass platform controls.
- Personal data: collect the minimum, store encrypted, delete when done.
- Never publish private individuals' details. Doxxing is harm, not research.

## Related from aiXis Studio

[awesome-network-security](https://github.com/aixisstudio/awesome-network-security) | [free-security-tools](https://github.com/aixisstudio/free-security-tools) | [osint-tools-list](https://github.com/aixisstudio/osint-tools-list) | [security-interview-questions](https://github.com/aixisstudio/security-interview-questions) | **[Wiretap](https://github.com/aixisstudio/Wiretap)** - the firewall that knows whether you were there when data left.
