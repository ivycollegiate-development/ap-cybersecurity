# U4 L14 Worksheet — Current Event: Ransomware Case Study

**Name:** ________________________  **Period:** ___  **Date:** Jan 26, 2027

---

## Article: [To be distributed — recent ransomware incident, e.g., Change Healthcare / Ascension / CDK Global]

**Source:** ________________________________________________________________________
**Date:** ___________________________________________________________________________

---

## Part 1: Attack Chain Analysis (10 pts)

Map the incident to the **MITRE ATT&CK Enterprise** framework. Identify at least **one technique per tactic** observed in the article.

| Tactic | Technique ID | Technique Name | Evidence from Article |
|--------|--------------|----------------|----------------------|
| Initial Access | | | |
| Execution | | | |
| Persistence | | | |
| Privilege Escalation | | | |
| Defense Evasion | | | |
| Credential Access | | | |
| Discovery | | | |
| Lateral Movement | | | |
| Collection | | | |
| Exfiltration | | | |
| Impact | | | |

---

## Part 2: Unit 4 Lens (15 pts)

Analyze the incident through each Unit 4 topic. For each, identify **one** control that **failed** or was **absent**, and **one** hardening/detection measure that **would have helped**.

| Topic | Failed/Absent Control | Hardening/Detection That Would Help |
|-------|----------------------|--------------------------------------|
| 4.1 — Device Vulnerabilities & Attack Surface | | |
| 4.2 — Authentication (Passwords, MFA, Tokens) | | |
| 4.3 — Protecting Devices (Hardening, Patching, Logging) | | |
| 4.4 — Detecting Attacks (HIDS, Network Monitoring, Alerting) | | |
| **Cross-cutting** (least privilege, segmentation, backups) | | |

---

## Part 3: Root Cause & Blast Radius (5 pts)

**a) What was the initial access vector?** ____________________________________________

**b) How did the attacker move laterally?** ____________________________________________

**c) What was the impact (encryption, exfiltration, downtime, ransom)?** _________________

**d) Could MFA have prevented initial access? Why or why not?** ________________________

**e) Could network segmentation have limited blast radius? How?** _______________________

---

## Part 4: Response & Recovery (5 pts)

**a) Did the victim pay the ransom?** _________________________________________________

**b) What was the recovery time objective (RTO)?** ____________________________________

**c) Were offline/immutable backups available?** _______________________________________

**d) What post-incident hardening was announced?** ____________________________________

**e) One lesson for our Unit 4 labs:** _________________________________________________

---

## Part 5: MITRE ATT&CK Navigator (5 pts)

**Instructions:** Open https://mitre-attack.github.io/attack-navigator/enterprise/
- Create a new layer
- Mark all techniques from Part 1 (score = 1)
- Export as JSON or screenshot
- **Attach or describe the top 3 techniques by score** that Unit 4 labs directly address:

1. ________________________________________ — Lab: ______________________________
2. ________________________________________ — Lab: ______________________________
3. ________________________________________ — Lab: ______________________________

---

## Discussion Prompt (for class)

> "Ransomware is fundamentally an **authentication + hardening + detection** failure. If any one of the three Unit 4 pillars had been robust, the incident would have been contained or prevented."
>
> **Agree or disagree?** Support with evidence from the case study.
>
> ________________________________________________________________________________
> ________________________________________________________________________________
> ________________________________________________________________________________