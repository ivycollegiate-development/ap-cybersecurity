# U4 L14 Quiz — Current Event: Ransomware Detection

**3 multiple-choice questions · 5 minutes · closed notes.** Opens the period; on the detection methods and coverage gaps from U4 L13.

**Name:** ____________________________  **Score:** ______ / 3

---

**1.** An attacker uses a legitimate, signed remote-management tool to deploy ransomware across a network. Which control gives the earliest warning?

A. Antivirus signature updates
B. Blocking all remote-management tools permanently
C. A longer password policy
D. Behavioural detection on the endpoint and authentication monitoring on the network — the tool is legitimate, so the signal is where and how it is used, not what it is

**2.** Which coverage gap is created by relying only on endpoint telemetry?

A. None, because endpoints see everything
B. Encrypted traffic inspection
C. Activity that never touches a monitored endpoint — lateral movement between servers, backup-appliance access, and cloud-service abuse
D. Physical access

**3.** After a ransomware incident, which evidence most directly establishes the initial access point?

A. Authentication and remote-access logs from the days preceding the first encryption, correlated with endpoint process lineage
B. The ransom note's wording
C. The encryption timestamps on affected files
D. The payment address

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | D | Legitimate tool: behaviour and context are the only signals |
| 2 | C | Endpoint coverage stops at the host boundary |
| 3 | A | Initial access precedes encryption; the correlation is what finds it |

**Item notes.** Item 3 is deliberately backward-looking — students want to start at the encryption event, which is the last thing that happened, not the first.
