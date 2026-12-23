# CRTA: Certified Red Team Analyst

**Holder:** Mohammed Rami Al-Jedi  
**Issuer:** CyberWarFare Labs (CWL)  
**Exam type:** Practical, hands-on  
**Date earned:** September 2026  
**Verification:** [Credential link](https://labs.cyberwarfare.live/credential/achievement/6aa2b49765159096badf7712)  

## Overview

CRTA is a hands-on red team certification from CyberWarFare Labs. It focuses on adversary methodology and MITRE ATT&CK techniques across external and internal environments.

## Core Competencies

- Red team methodology and the attack lifecycle
- MITRE ATT&CK tactics, techniques, and procedures
- External and internal attack paths
- Web and network attacks
- Windows and Linux environments
- Active Directory attacks, pivoting, and lateral movement

## Attack Lifecycle

```mermaid
flowchart LR
    A[External Recon] --> B[Initial Access]
    B --> C[Foothold]
    C --> D[Internal Discovery]
    D --> E[Pivoting]
    E --> F[Lateral Movement]
    F --> G[Objective]
```

## MITRE ATT&CK Mapping

| Tactic | ID | Example technique |
|---|---|---|
| Reconnaissance | TA0043 | Active Scanning (T1595) |
| Initial Access | TA0001 | Exploit Public-Facing Application (T1190) |
| Execution | TA0002 | Command and Scripting Interpreter (T1059) |
| Privilege Escalation | TA0004 | Exploitation for Privilege Escalation (T1068) |
| Credential Access | TA0006 | OS Credential Dumping (T1003) |
| Discovery | TA0007 | Network Service Discovery (T1046) |
| Lateral Movement | TA0008 | Remote Services (T1021) |
| Command and Control | TA0011 | Proxy (T1090) |

## Detection and Defense

| Activity | Detection idea | Mitigation |
|---|---|---|
| Network scanning | Alert on one source probing many ports or hosts | Segmentation, firewall filtering |
| Web exploitation | WAF and web server log monitoring | Patching, secure coding |
| Credential dumping | Monitor access to LSASS with EDR | LSA protection, Credential Guard |
| Lateral movement | Correlate unusual remote logons (Event ID 4624, types 3 and 10) | Tiered administration, restricted remote access |
| Pivoting / tunneling | Watch for unexpected internal relays and long-lived connections | Egress filtering, segmentation |

## Key Takeaways

- Red teaming is about thinking like an adversary and chaining small weaknesses.
- Network segmentation limits how far one compromised host can reach.
- Every offensive technique should map to a detection or a mitigation.

## Disclaimer

This document contains no exam questions, flags, lab addresses, or solutions. All techniques are for authorized security testing only.

## References

- [CyberWarFare Labs: Red Team Analyst (CRTA)](https://cyberwarfare.live/product/red-team-analyst)
- [MITRE ATT&CK](https://attack.mitre.org/)
