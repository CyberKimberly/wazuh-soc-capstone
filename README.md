# SOC Capstone: Wazuh Detection and Incident Response

## Overview
For my Coding Temple AI Cybersecurity capstone (SOC/SIEM track), I worked as a Tier 1 SOC analyst for Apex Shield, monitoring a fictional financial firm, Meridian Capital. I rebuilt a Wazuh SIEM lab, verified the log sources, wrote custom detection rules, ran four attack simulations, triaged every alert, and wrote a full NIST 800-61 incident response report.

All testing was done in my own lab. No real systems were involved.

## Lab setup
| Role | Host | IP | OS |
| --- | --- | --- | --- |
| Wazuh manager + Linux endpoint | kali-lab (agent 000) | 192.168.64.5 | Kali Linux |
| Domain controller | DC-01 (agent 002) | 192.168.64.10 | Windows Server 2022 |
| Windows workstation | Windows-Workstation-01 (agent 003) | 192.168.64.4 | Windows 11 Pro |
| Linux endpoint | Kali-Linux-Server-01 (agent 004) | 192.168.64.9 | Kali Linux |

Wazuh version 4.14.7. Verified log sources: Windows Event IDs 4624, 4625, 4688, 4720 and 7045, plus Linux auth and system logs (journald).

## Custom detection rules
| Rule | What it detects | Level | MITRE |
| --- | --- | --- | --- |
| 100001 | SSH brute force against a non-existent user (5 failures in 60s from one IP) | 12 | T1110.001 |
| 100002 | Windows failed logon spike (3 failures in 30s) | 12 | T1110 |
| 100003 | Account added to the local Administrators group | 14 | T1098 |
| 100005 | SSH brute force against a valid account (added after testing found a gap) | 12 | T1110.001 |

The full rule file is in [rules/](rules/). I tested every rule with `wazuh-analysisd -t` before restarting the manager, which caught a duplicate rule ID (Wazuh's sample rule also used 100001).

## Attack simulations
| # | Attack | Tool | Result |
| --- | --- | --- | --- |
| 1 | SSH brute force | Hydra | Detected. Rule 100001 caught invalid users, but brute force against the real root account slipped past it, so I wrote rule 100005 and re-ran the attack to confirm the gap was closed. |
| 2 | Port scan | Nmap (`-sS`) | **Not detected.** Wazuh is host-based and a stealth scan leaves no log on the endpoint. Fix: add a network IDS such as Suricata. |
| 3 | Repeated failed Windows logons | PowerShell | Detected by rule 100002, after I found Group Policy had switched logon auditing back to "No Auditing" and re-enabled it. |
| 4 | New admin account (persistence) | `net user` / `net localgroup` | Detected on the first try by rule 100003 at level 14. Test account removed afterward. |

## Key findings
- **A SIEM rule is only as good as the logging under it.** A Group Policy setting kept turning off logon auditing, which would have hidden a brute force attack completely.
- **Detection rules need to be tested with real attack tools.** Manual testing showed rule 100001 working; Hydra showed it missed attacks on valid accounts.
- **Host-based monitoring can't see network reconnaissance.** Wazuh plus a network IDS covers both layers.

## Incident report
The full NIST 800-61 incident response report is in [report/](report/). It includes an executive summary, alert summary table, detection gap analysis, MITRE ATT&CK mapping, containment and recovery steps, lessons learned, recommendations, and a triage record for every alert.

## What I learned
Building and testing my own detections taught me more than any lecture did. The most useful moments were the failures: the rule that missed a real account, the audit policy that kept turning itself off, and the scan that left no trace. Finding and closing those gaps is what I want to do as a SOC analyst.

## AI use
I used Claude to check my notes and revise my triage records. The investigation, testing and findings are my own.

