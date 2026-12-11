# AP Cybersecurity — Unit 4 Test: ANSWER KEY

**Not for distribution.** Section I is 20 MCQ × 1 point. Section II is the FRQ, 10 points, marked from the rubric printed in the test.

**Answer key — Section I:** `C A D B D  C A D B C  D A C B D  C B A D C`

---

## Section I — Item Analysis

| # | Ans | CED | Distractor control |
|---|---|---|---|
| 1 | C | 4.1 | Surface = every point of interaction; not a metric |
| 2 | A | 4.1 | CVE names it, CVSS scores it, neither proves use |
| 3 | D | 4.1/4.3 | No fix path: control, segment, or replace |
| 4 | B | 4.1 | Misconfiguration — no defect, the deployment exposes |
| 5 | D | 4.3 | TPM-only releases the key to any boot |
| 6 | C | 4.2 | Salt breaks grouping; slow hash breaks rate |
| 7 | A | 4.2 | Few passwords, many accounts, under the lockout |
| 8 | D | 4.2 | SMS proves a number, not a device |
| 9 | B | 4.2 | Origin binding kills the lookalike domain |
| 10 | C | 4.2 | Signed, not encrypted — payload is readable |
| 11 | D | 4.2 | Wide drift = replay path plus guessing surface |
| 12 | A | 4.2 | Low threshold: high FAR, low FRR |
| 13 | C | 4.3 | Patch debt = known, fixable, unfixed |
| 14 | B | 4.3 | Drop admin rights, drop unneeded software |
| 15 | D | 4.3 | Allowlist denies unknown by default |
| 16 | C | 4.3 | Telemetry, behaviour, reconstruction |
| 17 | B | 4.3 | Valid signature kills hash and blocklist |
| 18 | A | 4.3 | File integrity and host events only |
| 19 | D | 4.3 | Failures then a success — the pattern is the finding |
| 20 | C | 4.3 | Untuned rules train analysts to ignore the console |

**Grading note.** Anything at or below 13/20 signals the unit's core is not secure. The three items that most often separate a strong paper from a weak one are 6, 10, and 17 — salt-and-slow-hash, signed-not-encrypted, and behavioural detection. If the class median on those three is under 2/3, re-teach before the cumulative midterm rather than after.

---

## Section II — FRQ Marking Guide

**Total 10 points, 2 per part. Mark one part across the whole set before moving on.**

### (a) Vulnerability classification — 2 points
Full credit: three weaknesses, each correctly labelled **configuration** or **design**, each tagged to a CED objective.

Expected set (accept equivalents):
- Shared `clinic` account with a never-changed, guessable password — **configuration**, 4.2
- Unpatched reception client with a published remote-read flaw — **configuration**, 4.1
- Backup appliance reachable from every workstation with the same credential — **design**, 4.3

Common errors: labelling the USB incident itself as the vulnerability (it is the delivery method); mixing "design" and "configuration" by labelling everything design; naming a weakness without a topic tag.

### (b) Authentication failure — 2 points
Full credit requires the accountability argument: one account shared by five people means no logon can be attributed to a person, so after the incident the clinic cannot say which workstation or which user was active when — the intrusion cannot be scoped. One leaked password grants every room.

Replacement: individual named accounts, role-based permissions, a second factor, and for staff who move between rooms a credential that travels with the person (a badge-bound smart card, passkey, or their own account on each machine) rather than a shared desktop login.

Half credit for "use strong passwords" or "change the password regularly" with no identity model named.

### (c) Attack surface reduction — 2 points
One point per control **with mechanism**:
- Block or disable removable-media autorun and apply allowlisting, so an unknown binary on the drive cannot execute — the drive can still be read, but nothing runs from it.
- Remove local administrator rights, so a payload that does execute cannot install services, disable protection, or write to system locations.

No credit for naming a control without a mechanism ("use antivirus").

### (d) Encryption and backups — 2 points
Full credit must state plainly that **workstation encryption would not have prevented this**: full-disk encryption protects data at rest against physical theft, and the running operating system decrypts transparently, so ransomware encrypts files exactly as the user would.

Second point: a verified, offline or immutable backup converts recovery from "38 hours of records lost, integrity unknown" to a restore to a known-good point without payment — and a backup appliance reachable with the same credential is itself a ransomware target, which is why the copy must be off the network and append-only.

Zero for any answer claiming encryption stops ransomware.

### (e) Detection — 2 points
One point per log source **paired with a specific indicator**:
- Endpoint telemetry: one process renaming thousands of files within minutes and deleting shadow copies / volume snapshots.
- USB device-insertion records: a removable device mounted on an examination-room workstation outside normal activity, immediately followed by mass file writes.
- Authentication logs: the shared `clinic` account showing simultaneous sessions on two workstations, or a logon at an hour the clinic is closed.
- Backup appliance access log: a workstation account authenticating to the appliance outside the backup window.

No credit for "install a SIEM" or "monitor the network" without an indicator.

---

## Score bands (Section II)

| Band | Marks | Reading |
|---|---|---|
| Strong | 9–10 | Would score on the AP exam without adjustment |
| Secure | 7–8 | Mechanism understood; one part thin |
| Developing | 4–6 | Correct vocabulary, weak application to the scenario |
| Weak | 0–3 | Generic answers, no contact with the scenario |

**Record item-level and part-level misses.** U4 L18's flex period is built from them, and the cumulative midterm revision should start from the three most-missed criteria.
