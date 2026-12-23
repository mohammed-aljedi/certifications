# eCPPTv3: Certified Professional Penetration Tester

**Holder:** Mohammed Rami Al-Jedi  
**Issuer:** INE Security  
**Exam type:** Practical, hands-on  
**Date earned:** July 2026  
**Verification:** [Credential link](https://certs.ine.com/0525307e-7af1-4781-99bc-b6ff329db021)  

## Overview

eCPPT is a practical penetration testing certification from INE Security. This report summarizes the knowledge areas it assesses, how they connect in a real engagement, and how the matching risks can be mitigated.

## Exam Domains

| Domain | Weight | Focus |
|---|---|---|
| Active Directory Penetration Testing | 30% | Enumeration, weak credentials, AS-REP Roasting, Pass-the-Hash / Pass-the-Ticket, Domain Admin |
| Exploitation & Post-Exploitation | 25% | Service exploitation, privilege escalation, hash cracking, unsecured credentials |
| Initial Access | 15% | Username enumeration, password spraying, remote service brute force |
| Web Application Penetration Testing | 15% | SQL injection, XSS, command injection, vulnerable components |
| Information Gathering & Reconnaissance | 10% | Host and port scanning, service enumeration |
| Exploit Development | 5% | Modifying exploit code, stack and buffer overflows |

## Methodology

```mermaid
flowchart LR
    A[Reconnaissance] --> B[Enumeration]
    B --> C[Initial Access]
    C --> D[Privilege Escalation]
    D --> E[Lateral Movement]
    E --> F[Domain Compromise]
    F --> G[Reporting]
```

## Risks and Mitigations

| Weakness | Recommended mitigation |
|---|---|
| Weak or reused passwords | Strong password policy, banned-password lists, MFA |
| Accounts without Kerberos pre-authentication | Enable pre-authentication; use long passwords where it cannot be enabled |
| Pass-the-Hash | Unique local admin passwords (Windows LAPS), tiered administration, Credential Guard |
| SQL / command injection | Parameterized queries, input validation, least-privilege service accounts |
| Cross-site scripting | Context-aware output encoding, Content Security Policy |
| Outdated components | Asset inventory and patch management |
| Stored plaintext credentials | Secrets manager, periodic secret scanning |

## Key Takeaways

- Thorough enumeration shapes every later phase.
- Active Directory carries the largest weight, so identity security is central.
- A finding is useful only when it comes with impact and a clear fix.

## Disclaimer

This document contains no exam questions, flags, lab addresses, or solutions. All techniques are for authorized security testing only.

## Reference

- [INE Security: eCPPT Certification](https://ine.com/security/certifications/ecppt-certification)
