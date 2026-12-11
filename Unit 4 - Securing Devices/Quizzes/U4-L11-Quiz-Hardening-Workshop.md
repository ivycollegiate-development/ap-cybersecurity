# U4 L11 Quiz — Device Hardening Workshop

**3 multiple-choice questions · 5 minutes · closed notes.** Entry ticket to the workshop.

**Name:** ____________________________  **Score:** ______ / 3

---

**1.** A workstation user is a local administrator, browses the web, and opens email attachments. Which change reduces risk most?

A. A longer password
B. Removing local administrator rights, so a successful exploit in the browser or an attachment cannot install services or change security settings
C. A second antivirus product
D. Encrypting the disk

**2.** Which action reduces attack surface rather than detecting or containing an attack?

A. Uninstalling unused services and blocking execution of unapproved binaries
B. Deploying EDR on the endpoint
C. Forwarding logs to a SIEM
D. Adding a network IDS sensor

**3.** A workstation misses two consecutive critical updates because the update service was disabled by a user. Which control would have prevented the gap?

A. A stronger password policy
B. Full-disk encryption
C. Central patch management with compliance reporting, so a device that stops receiving updates is visible rather than silently absent
D. A host firewall

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | B | Privilege removal caps the consequence of any successful exploit |
| 2 | A | Reduction changes what can be attacked; the others observe or contain |
| 3 | C | Visibility, not intention, is what closes a patch gap |

**Item notes.** Item 3 is the workshop's first task in question form — students will meet the same scenario in the device audit.
