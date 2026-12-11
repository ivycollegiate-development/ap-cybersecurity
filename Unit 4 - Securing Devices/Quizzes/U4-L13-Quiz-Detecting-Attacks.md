# U4 L13 Quiz — Detecting Attacks: EDR and HIDS

**4 multiple-choice questions · 5 minutes · closed notes.** On the host IDS lab and detection concepts.

**Name:** ____________________________  **Score:** ______ / 4

---

**1.** Which detection method is most likely to catch a never-seen ransomware binary that is signed with a stolen certificate?

A. Behavioural detection — mass file modification by one process, extension changes, and shadow-copy deletion
B. Signature matching on the file hash
C. A blocklist of known malicious IP addresses
D. A reputation service lookup on the certificate

**2.** What does EDR provide that a host-based intrusion detection system alone typically does not?

A. Encryption of the endpoint's disk
B. Network segmentation
C. Continuous endpoint telemetry with process lineage, plus response actions — isolate the host, kill a process, quarantine a file — and a queryable record for reconstruction
D. Physical access control

**3.** A HIDS watches `/etc`, `/usr/bin`, and the boot configuration. Which attack would it still miss?

A. Replacement of a binary in `/usr/bin`
B. Data exfiltration by a process that only reads files outside those paths and sends them over the network — file integrity is not network behaviour
C. A change to the bootloader configuration
D. Modification of a user's shell profile inside `/etc`

**4.** Analysts receive 1,400 alerts a day and action 40. Which statement best describes the problem?

A. The analysts are underworked
B. The 1,360 unactioned alerts are being handled by automation
C. Volume proves coverage
D. Detection is untuned: rules without thresholds or baselines produce volume that trains analysts to ignore the console, so the real coverage is the 40 investigated, not the 1,400 raised

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | A | A valid signature defeats signature and reputation checks; behaviour is the only remaining signal |
| 2 | C | Telemetry plus response plus reconstruction, not just alerting |
| 3 | B | File integrity cannot see reads and network sends; that is EDR or network telemetry |
| 4 | D | Volume is a symptom; actioned alerts are the measure |

**Item notes.** Item 3 is the coverage-gap exercise in question form. Item 4 should be answered by every student — it is the reason the unit teaches tuning.
