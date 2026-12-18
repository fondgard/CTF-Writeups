# Security Assessment & CTF Portfolio

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Methodology: PTES](https://img.shields.io/badge/Methodology-PTES-blue)](#)
[![Scoring: CVSS v3.1](https://img.shields.io/badge/Scoring-CVSS%20v3.1-orange)](#)

A curated portfolio of penetration testing reports and technical CTF walkthroughs conducted in authorized, isolated training environments. The reports follow structured assessment standards (**PTES**), **CVSS v3.1** risk scoring, and provide actionable remediation guidance alongside technical findings.

> **LEGAL DISCLAIMER & DATA PROTECTION (GDPR / DSGVO):**  
> All assessments, techniques, and walkthroughs documented in this repository were conducted strictly within authorized, intentionally vulnerable training lab environments (such as [TryHackMe](https://tryhackme.com)) for educational and defensive security research purposes only. No external production systems were targeted, no Denial-of-Service testing was performed, and no real personal data under EU GDPR / German DSGVO was accessed or processed. All lab flags (`user.txt`, `root.txt`) and sensitive proof-of-compromise artifacts are redacted.

## Reports & Walkthroughs

| Assessment | Platform | Focus Areas | Standard | Report |
| :--- | :--- | :--- | :--- | :--- |
| **Enterprise** | TryHackMe (Hard) | Windows Active Directory, SMB enumeration, Git commit history leak, Kerberoasting, Service ACL abuse | Walkthrough | [Markdown](CTF-Walkthroughs/Enterprise/README.md) · [PDF](CTF-Walkthroughs/Enterprise/ENTERPRISE%20CTF%20WRITE-UP.pdf) |
| **Daily Bugle** | TryHackMe (Hard) | Joomla! CVE-2017-8917 (SQLi), web template RCE, database password reuse, `sudo yum` privilege escalation | PTES + CVSS v3.1 | [Markdown](Penetration-Tests-Reports/Daily%20Bugle/README.md) · [PDF](Penetration-Tests-Reports/Daily%20Bugle/PENETRATION%20TEST%20REPORT_%20DAILY%20BUGLE.pdf) |
| **Internal** | TryHackMe (Hard) | WordPress enumeration & RCE, SSH local port forwarding, Docker/Jenkins pivoting, cleartext credential exposure | PTES + CVSS v3.1 | [Markdown](Penetration-Tests-Reports/Internal/README.md) · [PDF](Penetration-Tests-Reports/Internal/PENETRATION%20TEST%20REPORT_%20INTERNAL.pdf) |

## Repository Structure

```text
CTF-Writeups/
├── CTF-Walkthroughs/
│   └── Enterprise/                 # Active Directory CTF write-up (MD, PDF, redacted screenshots)
├── Penetration-Tests-Reports/
│   ├── Daily Bugle/                # PTES penetration test report (MD, PDF, redacted screenshots)
│   └── Internal/                   # PTES penetration test report (MD, PDF, redacted screenshots)
├── LICENSE
└── README.md
```
