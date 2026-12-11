# AP Cybersecurity — Unit 4 Test: ANSWER KEY

**Not for distribution.** Section I is 20 MCQ × 1 point. Section II is the FRQ, 10 points, marked from the rubric printed in the test.

**Answer key — Section I:** `C A D B D  C A D B C  D A C B D  C B A D C`

---

## Section I — Item Analysis

| # | Answer | CED | What the item tests | Why the distractors fail |
|---|---|---|---|---|
| 1 | C | 4.1 | Attack surface = every point of interaction | A confuses the vulnerability count with the surface; B is one control, not the surface; D is a consequence |
| 2 | A | 4.1 | CVE names the vulnerability; CVSS scores severity; neither proves exploitation | B swaps the two identifiers; C reads severity as activity; D reads disclosure as compromise |
| 3 | D | 4.1/4.3 | End-of-life = no fix path, so compensating controls or replacement | A and B assume an unpublished flaw is not exploitable; C overstates antivirus |
| 4 | B | 4.1 | Misconfiguration: the software has no defect, the deployment exposes it | A is the "it must be a bug" reflex; C and D are unrelated classes |
| 5 | D | 4.3 | TPM-only sealing releases the key without a user secret at boot | A treats encryption as absolute; B inverts the at-rest property; C invents a TPM-sharing model |
| 6 | C | 4.2 | Salt defeats precomputation and identical-hash grouping; a slow hash defeats rate | A is the most-selected wrong answer — both are hashes, only one is salted and slow; B invents a salt-as-key use; D is false |
| 7 | A | 4.2 | Password spraying: few passwords, many accounts, under lockout | B is credential stuffing (known username-password pairs); C is exhaustive search; D attacks stolen hashes |
| 8 | D | 4.2 | SMS proves a phone number, not a device; porting breaks the assumption | A discards the second factor; B overgeneralises from one weak factor; C is factually wrong about TOTP |
| 9 | B | 4.2 | Origin-bound credentials are phishing-resistant by construction | A and C expiring or approved codes can still be relayed to a real site; D is guess-resistant, not phishing-resistant |
| 10 | C | 4.2 | JWT is signed, not encrypted; the payload is readable Base64URL | A is the unit's most persistent misconception; B confuses a signature with confidentiality; D confuses transit protection |
| 11 | D | 4.2 | A wide drift window creates a replay path and a larger guessing surface | A ignores replay; B misnames the failure class; C confuses time-based with knowledge-based |
| 12 | A | 4.2 | Low threshold: higher FAR, lower FRR | B inverts the trade-off; C and D are different properties entirely |
| 13 | C | 4.3 | Patch latency expressed as sustained exposure (patch debt) | A treats release as remediation; B is an unsupported absolute; D is factually wrong |
| 14 | B | 4.3 | Attack surface reduction by removing privilege and unneeded software | A adds tools without shrinking the target; C and D are useful controls that do not reduce what can be attacked |
| 15 | D | 4.3 | Allowlisting permits only named binaries to execute | A is detection after the fact; B is network scope; C protects data at rest |
| 16 | C | 4.3 | EDR = endpoint telemetry + behavioural detection + reconstruction | A reduces EDR to a console; B is false; D inverts the two |
| 17 | B | 4.3 | Behavioural pattern catches signed, unknown-hash activity | A and D depend on knowing the file; C is reactive by definition |
| 18 | A | 4.3 | HIDS sees file integrity and host activity a network sensor cannot | B is a NIDS function; C requires a TLS-terminating proxy; D is not a detection function |
| 19 | D | 4.3 | The pattern of failures then a success constitutes the finding | A is one record seen in isolation; B is normal activity; C is unrelated |
| 20 | C | 4.3 | Untuned rules cause alert fatigue; measure actioned alerts | A reads inaction as coverage; B disables signal along with noise; D equates volume with quality |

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
