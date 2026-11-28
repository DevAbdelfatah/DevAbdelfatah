# Abdelfattah Abdelhamed

**Security tooling developer.** I build the tools I use to look at attack surfaces: a Python CLI that audits DNS, TLS and HTTP posture, and a browser analyzer that flags risky links without sending them anywhere.

[Preview my profile on UQuick](https://uquick.online/p/debo)

I work on the defensive side. No exploit payloads, no brute force, no evasion - tools that say what is exposed and why it matters.

---

## What I build

### [4T-RECON](https://github.com/DevAbdelfatah/4T-RECON) - attack-surface audit CLI

![4T-RECON running an audit](https://raw.githubusercontent.com/DevAbdelfatah/4T-RECON/main/4t-recon-audit.png)

One command runs DNS, TLS and HTTP checks against a target you are authorized to assess, stores every scan in SQLite, and reports what changed since the last one.

- DNS records and email policy: A, AAAA, MX, NS, TXT, CAA, SOA, SPF, DMARC
- Verified TLS handshake, protocol and certificate expiry
- HTTP security headers and transport policy
- Passive subdomain discovery from Certificate Transparency logs
- Scan history, regression diff between scans, HTML / JSON / CSV export
- Refuses to run without an explicit authorization flag

```bash
git clone https://github.com/DevAbdelfatah/4T-RECON.git
cd 4T-RECON && ./install.sh
4trecon audit example.com -y
```

Real output from `4trecon audit example.com -y`:

```text
[+] Audit Completed for example.com (Scan #1)
    - TLS Protocol : TLSv1.3 (Verified: True)
    - HTTP Status  : 200 (HTTPS Enforced: True)
    - Total Findings: 9
      * [Medium] Missing HTTP Strict Transport Security (HSTS)
      * [Low] Missing Content-Security-Policy (CSP)
      * [Low] Missing Certification Authority Authorization (CAA) Record
```

### [4T-LINK](https://github.com/DevAbdelfatah/4T-LINK) - URL risk analyzer

![4T-LINK analyzing a suspicious URL](https://raw.githubusercontent.com/DevAbdelfatah/4T-LINK/main/4t-link-demo.png)

A single-file web app that reads a link the way an attacker builds one: phishing keywords in the path, brand typosquatting, IP hosts, punycode, high-risk TLDs, URL shorteners, embedded redirects, double extensions. 25+ rules, batch mode for up to 20 links, and the URL never leaves the browser.

[Live demo](https://devabdelfatah.github.io/4T-LINK/) · [AI edition](https://github.com/DevAbdelfatah/4T-LINK-AI), with model-assisted explanations and optional threat-intelligence lookups

### Small tools and guides

| Repo | What it is |
| --- | --- |
| [headgrade](https://github.com/DevAbdelfatah/headgrade) | Grades a site's HTTP security headers in one request. Python standard library only, with tests. |
| [web-hardening-guide](https://github.com/DevAbdelfatah/web-hardening-guide) | Copy-paste fixes for the findings an audit reports: HSTS, CSP, SPF, DMARC, CAA, TLS. |
| [awesome-defensive-recon](https://github.com/DevAbdelfatah/awesome-defensive-recon) | A short curated list of defensive recon tools and references. |

---

## How I work

- **Authorized scope first.** 4T-RECON will not touch a target without `-y`, and its README states the rule: systems you own or have written permission to assess.
- **Evidence over adjectives.** Findings carry a severity and a reason, not a number out of nowhere.
- **Reports people can act on.** Every scan exports to HTML, JSON or CSV, and every diff says what got worse.

## Stack

Python · Bash · SQLite · TypeScript / React · HTML / CSS / JavaScript · PHP / MySQL · Linux (Kali, Debian, Termux)

## Currently

Building out 4T-RECON and 4T-LINK, and writing hardening guides from what the audits find. Each repo says what works today.

## Contact

Open an issue on the repository you are asking about - that is the fastest way to reach me.
