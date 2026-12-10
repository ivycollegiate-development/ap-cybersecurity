# AP Cybersecurity — Pacing Calendar (2026-2027)

Based on ICA 2026-27 Calendar (v1). 45-min class periods, 5 days/week.
*Taiwan Context: All units integrate Taiwan-specific scenarios (threat landscape, semiconductor industry, local regulations, critical infrastructure). See unit lesson plans for details.*
*🧩 Saturday CTF Track: See Saturday-CTF-Sessions.md for the full Saturday schedule (~15 sessions across the year). Each unit's lesson plan cross-references the relevant CTF sessions in its **🧩 Saturday CTF Alignment** section.*

## Course Model & Conventions

- **Tech days = Mon/Wed/Fri** — direct instruction, GitHub labs, computer work.
- **Paper days = Tue/Thu** — no computers; case studies, peer review, FRQ walk-throughs, pre-lab prep, sprints, synthesis.
- **⚡ Graded HW Quiz** — every class period opens with a 5-10 min graded quiz on the previous night's homework (homework due 20:30 the night before; weekend homework due Sun 20:30). Paper days = paper quiz; tech days = quick MCQ. This is the "quiz tests prev night HW" rhythm — gives a nuanced signal of what students got and didn't get.
- **📝 Unit Test** — one explicit paper-based test period per unit (Units 1-5).
- **📄 Paper day** — substantive, unit-specific activity (never generic).
- **🧘 Study-Hall/Prep Day** (Unit 1 only) — quick review of the previous day or unit + student work time on whatever is due next for that unit/time frame. Not a content delivery day.
- **🔄 Flex Day** — catch-up buffer, review weak LOs, extend labs. Not content delivery.
- **Break assignments** are assigned in the last class before each break and collected the first class back (⚡ quiz covers them).

**Key School Dates (Instructional):**
- Term 1: Aug 31 - Oct 30 (Fall Break dismiss @12:30 Oct 30)
- Term 2: Nov 9 - Dec 18 (Winter Break dismiss @12:30 Dec 18)
- Term 3: Jan 4 - Feb 2 (CNY Half Day dismiss @12:30 Feb 2, Periods 1-4 meet; CNY Break Feb 3-14)
- Term 3 cont: Feb 15 - Apr 2 (Spring Break dismiss @12:30 Apr 2)
- Term 4: Apr 12 - Late May (AP exam window ~1st-2nd week May)
- Finals: May 31 - Jun 3

**Grading weights (Course-Syllabus.md):** Labs 40% | Quizzes/Assessments 25% | Projects 20% | Participation 5% | Midterm 10% — no school final exam (AP Cybersecurity Exam May 5, 2027 is the culminating assessment).

---

## Unit 1: Introduction to Security (18 periods — 12 tech + 3 paper + 3 study-hall)

| Period | Date | Day | Topic | Activity |
|--------|------|-----|-------|----------|
| — | Sep 1 | Tue | Orientation / syllabus day (teacher presents — students no tech) | No content period. Aug 31 = no class (school-wide assessment) |
| P1 | Sep 2 | Wed | Course Intro: Why Cybersecurity Matters + GitHub Setup | Syllabus, threat landscape, pre-assessment, vocab preview. GitHub account + Classroom setup |
| **SH1** | **Sep 3** | **Thu** | **🧘 Study-Hall/Prep 1** | ⚡ Quiz on P1 HW. Quick review: course structure, threat landscape, GitHub basics. Work time: finish GitHub setup, vocab flashcards, prep for P2 |
| P2 | Sep 4 | Fri | Social Engineering Tactics & Human Instincts (S.E.T.) | 🐙 GITHUB ACTIVITY: fork apcyber-u1-phishing-samples, file Issue classifying 5 emails. Cyber Attack of the Day |
| P3 | Sep 7 | Mon | Victim Impacts & Full Tactic Coverage | Complete CED tactics (consensus, familiarity, scarcity, authority). Roleplay attacker/victim. Update P2 Issues |
| P4 | Sep 8 | Tue | 📄 Paper: Phishing Lab Review | Class discussion + peer review of P2 Issue classifications vs S.E.T. framework. Exemplary Issues highlighted |
| P5 | Sep 9 | Wed | Password Attack Signs & Weak Authentication | Scenario 1B login analysis. Credential stuffing, brute force, password spraying. 💻 demo (projected) |
| **SH2** | **Sep 10** | **Thu** | **🧘 Study-Hall/Prep 2** | ⚡ Quiz on P5 HW. Quick review: password attacks, Scenario 1B. Work time: P6 guided notes, catch up on P2 Issues, vocab |
| P6 | Sep 11 | Fri | Strengthening Authentication — Lab | 🐙 GITHUB LAB: Password Strength Analyzer (fork, run cracker, PR findings, Action validates) |
| P7 | Sep 14 | Mon | Adversary Types | Six adversary categories. "Draw the Adversary" matching game |
| P8 | Sep 15 | Tue | 📄 Paper: Adversary Types Review + FRQ Walk-Through | Threat profiles per adversary (motive, target, methods). FRQ practice. Exit ticket: match 6 scenarios |
| P9 | Sep 16 | Wed | Wireless Attacks + Personal Protection (Combined 1.3.B + 1.3.C) | ⚠️ Evil twin demo (teacher-only). Public Wi-Fi protections: VPN, HTTPS, cert checking |
| P10 | Sep 17 | Thu | 📄 Paper: Preview AI Attacks & Defense | Real phishing vs AI-generated email vote. Pre-reading CED excerpt. Vocab: LLM, voice cloning, deepfake, adversarial AI |
| P11 | Sep 18 | Fri | 🔄 Flex / Overflow Lab Day | Optional open lab in apcyber-u1-password-strength-lab; explore apcyber-u1-vulnerable-code-lab repo for P14. GitHub workflow troubleshooting |
| P12 | Sep 21 | Mon | 1.4: AI-Based Cybersecurity Attacks | Voice cloning demo. 🐙 GITHUB ACTIVITY: fork apcyber-u1-ai-phishing-samples, Issue with analysis |
| **SH3** | **Sep 22** | **Tue** | **🧘 Study-Hall/Prep 3** | ⚡ Quiz on P12 HW. Quick review: AI attacks, whole-unit recap. Work time: P13/P14 prep, study for Unit 1 test, catch up on labs |
| P13 | Sep 23 | Wed | AI in Cyber Defense — Tools & Concepts | Copilot/CodeQL, anomaly detection, automated IR. 💻 Live CodeQL demo. Preview P14 lab |
| — | Sep 24 | Thu | **No class — Mid-Autumn Festival** | |
| P14 | Sep 25 | Fri | 1.5 cont.: AI Defense Lab + Scenario 1E | 🐙 GITHUB LAB: AI-Powered Code Review (fork vulnerable-code repo, AI analysis, fix via PR, Action runs checks) |
| P15 | Sep 28 | Mon | Unit 1 Review & Test | Kahoot-style review (hardest LOs: 1.5.A, 1.3.B, 1.3.C), concept map, practice MCQs. **📝 UNIT 1 TEST (paper-based)** |

**Unit 1 GitHub labs (3):** P2 apcyber-u1-phishing-samples (Issue classification) · P6 apcyber-u1-password-strength-lab (PR + Action) · P14 apcyber-u1-vulnerable-code-lab (AI code review + CodeQL).
**Break assignment:** none (unit completes before any break).

---

## Unit 2: Securing Spaces (Sep 29 - Nov 13, 29 periods, test on P29)

*Dates below are authoritative and mirror the `26-27 AP CyberSecurity` tab of the Jones Lesson Plans sheet.*
*AP Cyber is seniors-only: no PSAT testing block affects this section, so Oct 14-15 run as normal class days.*

| Period | Date | Day | Topic | Activity |
|--------|------|-----|-------|----------|
| P1 | 09/29 | Tue | 2.1 — Case Study: ShinyHunters Breach of FBIjobs.gov | Taiwan Threat Brief opener. Read the case; sort claimed vs reporter-confirmed. Groups map vulnerability -> exploit -> impact |
| P2 | 09/30 | Wed | 2.1 — Phases of a Cyberattack | |
| P3 | 10/01 | Thu | 2.1 — Risk Assessment | |
| P4 | 10/02 | Fri | 2.1 — Defense in Depth | |
| P5 | 10/05 | Mon | Flex / Catch-Up Day | |
| P6 | 10/06 | Tue | 2.1 — Risk Management Options | |
| P7 | 10/07 | Wed | 2.1 — Lab: Risk Register | |
| P8 | 10/08 | Thu | 2.2 — Physical Vulnerabilities & Attacks | |
| P9 | 10/09 | Fri | 2.2 — Physical Attack Case Studies | |
| P10 | 10/12 | Mon | 2.3 — Protecting Physical Spaces | |
| P11 | 10/13 | Tue | 2.3 — Lab: Physical Security Audit | |
| P12 | 10/14 | Wed | 2.4 — Video Surveillance & Access Logs | |
| P13 | 10/15 | Thu | 2.4 — Detecting Physical Attacks: Log Analysis and Alerting (Paper Day) | |
| P14 | 10/16 | Fri | 2.4 — Lab: Badge Log Analysis | |
| P15 | 10/19 | Mon | 2.4 — Video & Log Correlation | |
| P16 | 10/20 | Tue | 2.2-2.4 — Mini-Project: Design (Day 1) | |
| P17 | 10/21 | Wed | 2.2-2.4 — Mini-Project: Peer Review (Day 2) | |
| P18 | 10/22 | Thu | 2.2-2.4 — Mini-Project: Presentations (Day 3) | |
| P19 | 10/23 | Fri | Unit 2 Review | |
| P20 | 10/26 | Mon | 2.4 — Detecting Physical Attacks: Sensors, Logs, Alarms | |
| P21 | 10/27 | Tue | Mock MCQ Sprint: Unit 2 Review (Unit 2) | |
| P22 | 10/28 | Wed | Home Physical Security Synthesis + Audit Launch | |
| P23 | 10/29 | Thu | Fall Break Audit Work Day | |
| P24 | 10/30 | Fri | Flex / Catch-Up | |
| P25 | 11/09 | Mon | Unit 2 Review Day 1 (Unit 2) | |
| P26 | 11/10 | Tue | Unit 2 Review Day 2 (Unit 2) | |
| P27 | 11/11 | Wed | Mock MCQ Sprint: Unit 2 (Unit 2) | |
| P28 | 11/12 | Thu | Unit 2 Review Day 4 (Unit 2) | |
| P29 | 11/13 | Fri | Unit 2 Test | |

**Unit 2 GitHub labs:** Physical Security Audit (Oct 2) - Risk Register (Oct 7) - Badge Log Analysis (Oct 16).
**Mini-project (2.2-2.4):** Design Oct 20 - Peer Review Oct 21 - Presentations Oct 22.
**Fall Break (Oct 31 - Nov 8):** home physical-security audit, paper exercise, no tech. Assigned Oct 28 (P22) via single Classroom assignment "U2 L21–L22: Home Physical Security Synthesis + Fall Break Audit" (due Nov 9, topic Unit Tests). Work day Oct 29 (P23). Collected Nov 9. Taiwan-specific: shared building network infrastructure in local apartments, plus typhoon/flood physical resilience — students note 1 shared-infrastructure risk and 1 weather-resilience gap.
**Unit 2 Test:** Fri Nov 13 (P29). Review block Nov 9-12 falls BEFORE the test, not after.

---

## Unit 3: Securing Networks (22 periods — 0 flex)

*Starts Nov 16 (Unit 2 test consumed Nov 9-13). Compressed from APSI 25 periods: vocab drill merged into FRQ day, current event merged into synthesis day. **Revised 2026-12-02:** U3 L11 split across Nov 30 + Dec 2, downstream shifted one teaching day, the standalone Review Day 3 (FRQ) absorbed into Review Day 2. **Revised 2026-12-07:** Fri Dec 11 became a review day by decision — a full-length practice test, so Dec 11 holds a reinstated Review Day 3 and the unit test moved to Mon Dec 14; the scanning detection lab moved to Dec 15. 4 GitHub labs retained.*

| Period | Date | Day | Topic | Activity |
|--------|------|-----|-------|----------|
| P1 | Nov 16 | Mon | 3.1 Network Vulnerabilities — Identifying Common Attack Vectors | Direct instruction + guided notes. ⚡ HW quiz opens |
| P2 | Nov 17 | Tue | 📄 Case Study: Equifax Breach — Network Attack Path | Trace entry→lateral→exfil; which 3.1 vulns; segmentation fix |
| P3 | Nov 18 | Wed | 3.1 Network Vulnerabilities — How Adversaries Exploit Networks | Direct instruction + guided notes |
| P4 | Nov 19 | Thu | 📄 Pre-Lab: Wireless Security Audit Prep | Wi-Fi attack types, predict misconfig, key terms (WPA3, 802.1X) |
| P5 | Nov 20 | Fri | 🐙 GITHUB LAB: Wireless Security Audit Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| P6 | Nov 23 | Mon | 3.1 Network Vulnerabilities — Risk Assessment Framework | Direct instruction + guided notes |
| P7 | Nov 24 | Tue | 📄 FRQ Walk-Through: Network Intrusion Scenario + Vocabulary Drill (merged) | 3-part FRQ (3.1/3.2/3.3), peer-score. Vocab chain game folded in |
| P8 | Nov 25 | Wed | 3.2 Managerial Controls & Wireless — Policies, Acceptable Use | Direct instruction + guided notes |
| P9 | Nov 26 | Thu | 🦃 Thanksgiving Formal Dinner — **NO CONTENT** | Evening event only; no instruction, no deliverable. Optional reflection available async. |
| P10 | Nov 27 | Fri | 🐙 GITHUB LAB: Network Segmentation Sim | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| P11 | Nov 30 | Mon | 3.3 Network Segmentation — VLANs, Subnets, DMZs (Day 1) | Direct instruction + guided notes |
| P12 | Dec 1 | Tue | 📄 Peer Review: Segmentation Findings | Rubric exchange, compare findings, executive summary |
| P13 | Dec 2 | Wed | 3.3 Network Segmentation — VLANs, Subnets, DMZs (Day 2: build & defend) | Port map build, SCADA OT-VLAN extension, blast-radius trace *(inserted 2026-12-02)* |
| P14 | Dec 3 | Thu | 3.3 Network Segmentation — Zero Trust Architecture | Direct instruction + guided notes |
| P15 | Dec 4 | Fri | 3.4 Firewalls — Types, Rule Sets, Configurations | Direct instruction + guided notes (moved ahead of the lab) |
| P16 | Dec 7 | Mon | 🐙 GITHUB LAB: Firewall Config Lab | clone via <> Code (HTTPS) into VPS → code-server → run firewall_sim.py → attach 3 files in Classroom (no repo URL, no push) |
| P17 | Dec 8 | Tue | 📄 Unit 3 Review Day 1 — 3.1 Network Vulnerabilities | Attack-vector sort, Equifax TTP mapping, risk re-rank, top-3 reteach |
| P18 | Dec 9 | Wed | 📄 Unit 3 Review Day 2 — 3.2/3.3 + FRQ Practice | Firewall rubric exchange, 3.2/3.3 quick-fire, timed FRQ + scoring guide *(the short Review Day 3 was retired into this day; Dec 11 now carries a full-length practice test)* |
| P19 | Dec 10 | Thu | 📄 Mock MCQ Sprint + Synthesis (merged): Build Your Own Network Defense Plan | 5 timed MCQs, peer-grade; design VLAN/firewall/IDS for 50-person business, peer-critique; current event folded in |
| P20 | Dec 11 | Fri | 📄 Unit 3 Review Day 3 — Full-Length Practice Test | 20 MCQs + 1 FRQ under test conditions (45 min), self-scored with the key, error analysis by objective code on the study guide; no new content |
| **P21** | **Dec 14** | **Mon** | **📝 UNIT 3 TEST** | Paper-based, all 3.1-3.5 LOs (moved from Dec 11 — Dec 11 is now a review day) |
| P22 | Dec 15 | Tue | 🐙 GITHUB LAB: Network Scanning Detection Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL (applies 3.5) |

**Unit 3 GitHub labs (4):** P5 wireless-security-audit · P10 network-segmentation-sim · P16 firewall-config · P22 network-scanning-detection.
**Winter Break assignment (assigned in P22, collected Jan 4):** Unit 4 device inventory + pre-read of 4.1-4.2 CED excerpt (changed from old "network mapping + review packet" — bridges the Dec 16-18 Unit 4 start so pre-break content isn't forgotten).

> ✅ **COLLISION RESOLVED (2026-12-07):** the Sheet and this table disagreed over Mon Dec 14 — the sheet ran the U3 scanning detection lab there, this table opened Unit 4 with the France supermarket case study. Resolved in the Sheet's favour: **Dec 14 is the Unit 3 test, Dec 15 is the scanning detection lab**, so Unit 4 now has exactly one pre-break day (Dec 16, Stuxnet). The France ICS/OT case study and both remaining 4.1 blocks are parked in the backlog below.

---

## Unit 4: Securing Devices (18 periods)

*Reconciled to the Sheet 2026-12-07. **Starts Dec 16 with one pre-break day** (the Stuxnet case study); 4.1 opens Jan 4 on the return day with the Winter Break device audit in hand — the audit's Part 3 pre-reads CED 4.1-4.2, so the lesson consolidates homework already done instead of starting cold. Winter Break: Dec 19 - Jan 3. Two flex days survive inside the unit (Jan 27 and Feb 1); Jan 4's is gone, so there is **no room to append a lesson** — anything added must merge into a day that already carries content. **Feb 3 is the first day of the CNY break, not a class day** (calendar PDF: "Feb. 3-14 Chinese New Year"), so Unit 4 ends with one buffer day on Feb 1 and nothing after the test. Saturday sessions (not periods, but committed): Jan 16 CTF 0 picoCTF (mandatory), Jan 23 Session 2 (continued + writeup review); Jan 9 no class (teacher duty, dorm outings), Jan 30 no class (TEDx).*

| Period | Date | Day | Topic | Activity |
|--------|------|-----|-------|----------|
| P1 | Dec 16 | Wed | 📄 Case Study: Stuxnet — Device-Level Attack | Opens by defining "computing device" and naming the PLC; watch/brief, map the attack chain, device vulns, consumer device discussion. **Advance organiser for 4.1 on Jan 4** |
| P2 | Jan 4 | Mon | 4.1 Device Vulnerabilities — What Counts as a Computing Device? | Direct instruction + guided notes; Winter Break device audit collected; ⚡ graded HW quiz on the audit |
| P3 | Jan 5 | Tue | 📄 Pre-Lab: Authentication Bypass Lab Prep | Auth factors, predict weakest methods, key terms (MFA, OAuth) |
| P4 | Jan 6 | Wed | 4.2 Authentication — Passwords, MFA, Biometrics | Direct instruction + guided notes |
| P5 | Jan 7 | Thu | 📄 Vocabulary Drill + Concept Map: 4.1-4.2 Terms | Notecard drill + **malware taxonomy whiteboard** (this is where 4.1's malware classes are taught and assessed — see the retirement note below) |
| P6 | Jan 8 | Fri | 🐙 GITHUB LAB: Auth Bypass Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL; peer-share of findings |
| P7 | Jan 11 | Mon | 4.2 Authentication — Certificate-Based & Token Auth | Direct instruction + guided notes |
| P8 | Jan 12 | Tue | 📄 Pre-Lab: Device Hardening Workshop Prep | Hardening techniques, predict biggest impact, key terms |
| P9 | Jan 13 | Wed | 4.3 Protecting Devices — Hardening, Patching, Encryption | Direct instruction + guided notes |
| P10 | Jan 14 | Thu | 📄 FRQ Walk-Through: Stolen Laptop Scenario | 3-part FRQ (4.1/4.2/4.3) — **the attack chain here is where "how adversaries exploit devices" is taught**; peer-score |
| P11 | Jan 15 | Fri | 🐙 GITHUB LAB: Device Hardening Workshop | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL; peer-share |
| — | Jan 18-21 | Mon-Thu | **Midterm Exams — no AP Cyber class** | |
| P12 | Jan 22 | Fri | 🐙 GITHUB LAB: Host IDS Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL; first detection lab of the unit |
| P13 | Jan 25 | Mon | 4.4 Detecting Attacks on Devices — Antivirus, EDR, HIDS | Direct instruction + guided notes |
| P14 | Jan 26 | Tue | 📄 Current Event: Recent Ransomware Attack Analysis | CED framework, ransom-payment debate |
| P15 | Jan 27 | Wed | 🔄 Flex / Catch-Up Day | Buffer — the only one before the test |
| P16 | Jan 28 | Thu | 📄 Mock MCQ Sprint: Unit 4 Review | 5 timed MCQs, peer-grade, self-assessment, midterm Q&A |
| **P17** | **Jan 29** | **Fri** | **📝 UNIT 4 TEST** | Paper-based, all 4.1-4.4 LOs (converted from flex) |
| P18 | Feb 1 | Mon | 🔄 Flex / Catch-Up Day | Buffer |
| — | Feb 2 | Tue | **CNY Half Day — Periods 1-4 meet (dismiss 12:30) · AP Cyber (P6) NO CLASS** | |

### Unit 4 content with no period — disposition (was "deferred", now settled)

| Content | Where it lives now |
|---|---|
| 4.1 Types of Malware (standalone day) | **Retired into P5 (Jan 7).** The vocabulary drill's standards column already assesses LO 4.1.A-D, so the taxonomy is taught and assessed there. Plan file carries a `STATUS: NOT SCHEDULED` banner. |
| 4.1 How Adversaries Exploit Devices (standalone day) | **Retired into P10 (Jan 14) + P13 (Jan 25).** The stolen-laptop FRQ walks the exploit chain; 4.4 supplies the detection counterpoint. Plan file bannered. |
| France supermarket refrigeration hack (ICS/OT case study) | **No slot.** It was written to open Unit 4 before the Dec 14-17 block collapsed to one day. Plan file (Lesson 4.0) carries a `STATUS: NOT SCHEDULED` banner and its viewing guide stays on disk; it is the natural enrichment for a Feb 1 / Feb 3 flex if the class has slack, and it is not on the calendar until someone decides that. |
| Threat Modeling: Personal Device Attack Surface | Folded into the Dec 17 audit launch (pair-share) and the Jan 4 audit review. Never had its own sheet row. |

**🧧 CNY Break: Feb 3-14.** Classes resume Mon Feb 15. Assignment: device hardening checklist + Unit 5 pre-read.

---

## Unit 5: Securing Applications and Data (30 periods)

| Period | Date | Day | Topic | Activity |
|--------|------|-----|-------|----------|
| P1 | Feb 15 | Mon | 5.1 App/Data Vulnerabilities — SQL Injection, XSS, CSRF | Direct instruction + guided notes. ⚡ HW quiz opens |
| P2 | Feb 16 | Tue | 📄 Case Study: WannaCry — Application-Layer Attack | Vulnerability, spread, impact; EternalBlue timing question |
| P3 | Feb 17 | Wed | 5.2 Managerial & Access Controls — DAC, MAC, RBAC, ABAC | Direct instruction + guided notes |
| P4 | Feb 18 | Thu | 📄 Pre-Lab: Juice Shop Lab Prep | Web vuln list, predictions, OWASP Top 10 reference |
| P5 | Feb 19 | Fri | 🐙 GITHUB LAB: Juice Shop Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| P6 | Feb 22 | Mon | 5.3 Symmetric Cryptography — AES, DES, Key Management | Direct instruction + guided notes |
| P7 | Feb 23 | Tue | 📄 Peer Review: Juice Shop Findings | Compare vulns, risk ranking, remediation plan top 3 |
| P8 | Feb 24 | Wed | 5.4 Asymmetric Cryptography — RSA, ECC, PKI | Direct instruction + guided notes |
| P9 | Feb 25 | Thu | 📄 Access Control Deep Dive: DAC, MAC, RBAC, ABAC | 4-scenario exercise, RBAC for ICA, exit ticket |
| P10 | Feb 26 | Fri | 🐙 GITHUB LAB: Access Control Sim | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| P11 | Mar 1 | Mon | 5.4 Asymmetric Cryptography — Digital Signatures & Certificates | Direct instruction + guided notes |
| P12 | Mar 2 | Tue | 📄 Pre-Lab: Symmetric Encryption Lab Prep | Caesar cipher warmup, AES vs Caesar, key terms |
| P13 | Mar 3 | Wed | 5.5 Protecting Applications — Secure SDLC, Code Review, SAST/DAST | Direct instruction + guided notes |
| P14 | Mar 4 | Thu | 📄 Crypto Concept Map: Symmetric vs Asymmetric | Notecard drill, TLS whiteboard, "Crypto or not?" game + **Crypto in the Wild: Binance Hack supplement** (10 min — on-chain tx analysis: USDC freeze, Tornado Cash ZK, Aave loan, freezable vs unfreezable classification) |
| P15 | Mar 5 | Fri | 🐙 GITHUB LAB: Symmetric Encryption Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| P16 | Mar 8 | Mon | 5.6 Detecting Attacks on Data/Apps — WAF, DLP, Audit Logs | Direct instruction + guided notes |
| P17 | Mar 9 | Tue | 📄 Pre-Lab: PKI Simulation Lab Prep | Trace cert chain, compromised-CA prediction, key terms |
| P18 | Mar 10 | Wed | 🔄 Flex / Catch-Up Day | Buffer |
| P19 | Mar 11 | Thu | 📄 FRQ Walk-Through: E-Commerce Data Breach Scenario | 4-part FRQ (5.1/5.2/5.3-4/5.6), peer-score |
| P20 | Mar 12 | Fri | 🐙 GITHUB LAB: PKI Simulation Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| P21 | Mar 15 | Mon | 🔄 Flex / Catch-Up Day | Buffer |
| P22 | Mar 16 | Tue | 📄 Current Event: **Option A** Software Supply Chain Attack + 🇹🇼 TSMC Semiconductor Case Study **OR Option B** Binance Hack ($6.3B) — DeFi Laundering & Freezable/Unfreezable Dilemma | Option A: SolarWinds-style analysis, SDLC + detection synthesis; TSMC supply-chain FRQ exercise. **Option B:** voidzilla video (8 min) + worksheet — DevOps compromise, DeFi laundering, stablecoin freezes, AI attack angle. Students choose one; gallery walk covers both. |
| P23 | Mar 17 | Wed | 🔄 Flex / Catch-Up Day | Buffer |
| P24 | Mar 18 | Thu | 📄 Mock MCQ Sprint + Final Review: Units 1-5 | 5 timed MCQs (8 min), "one thing from each unit", AP strategy |
| P25 | Mar 19 | Fri | 🐙 GITHUB LAB: Secure Code Review Lab | clone via <> Code (HTTPS) into VPS → code-server → submit repo URL → peer-share |
| **P26** | **Mar 22** | **Mon** | **📝 UNIT 5 TEST** | Paper-based, all 5.1-5.6 LOs (converted from flex) |
| P27 | Mar 23 | Tue | 📄 Attack Tree Exercise: E-Commerce Platform | Build attack tree, label CED topics, gallery walk |
| P28 | Mar 24 | Wed | 🔄 Flex / Catch-Up Day | Buffer |
| P29 | Mar 25 | Thu | 📄 Secure SDLC Workshop: Design Review Simulation | Feature spec walk-through, security requirements, peer review |
| P30 | Mar 26 | Fri | 🔄 Flex / Catch-Up Day | Buffer |

**Unit 5 GitHub labs (5):** P5 juice-shop · P10 access-control-sim · P15 symmetric-encryption · P20 pki-simulation · P25 secure-code-review.

**Unit 5 Paper Day Worksheets (new):**
- P14 (Mar 4): `U5-L14-Crypto-Concept-Map-Binance-Supplement.md` — Crypto in the Wild supplement (10 min)
- P22 (Mar 16): `U5-L22-Current-Event-Binance-Hack.md` — Option B full worksheet (45 min)

---

## Capstone & Practice Exam (Mar 29 - Apr 1)

| Period | Date | Day | Topic | Activity |
|--------|------|-----|-------|----------|
| C1 | Mar 29 | Mon | Capstone work day | Project work |
| C2 | Mar 30 | Tue | Capstone work day | Project work |
| C3 | Mar 31 | Wed | Capstone presentations | Presentations |
| **C4** | **Apr 1** | **Thu** | **📝 FULL PRACTICE EXAM (all units)** | Timed full exam. **Self-keyed over Spring Break** — students score their own work using the key, identify weak units. No new content begins pre-break |
| — | Apr 2 | Fri | Spring Break dismiss @12:30 | Half day |

**🌸 Spring Break: Apr 2-11.** Assignment: self-key practice exam + targeted flashcards for weakest units (deliverable: 3 weak-topic summaries submitted).

---

## AP Exam Preparation (~10 periods)

| Period | Date | Day | Topic |
|--------|------|-----|-------|
| 106 | Apr 12 | Mon | Course-wide review: Units 1-2 (results-driven from practice exam) |
| 107 | Apr 13 | Tue | Course-wide review: Unit 3 |
| 108 | Apr 14 | Wed | Course-wide review: Unit 4 |
| 109 | Apr 15 | Thu | Course-wide review: Unit 5 |
| 110 | Apr 16 | Fri | Practice exam (MC) round 2 |
| — | Apr 17 | Sat | Earth Day Event |
| 111 | Apr 19 | Mon | Practice exam review; score distribution, the three worst items |
| 112 | Apr 20 | Tue | FRQ / performance task practice (timed) |
| — | Apr 21 | Wed | PSAT G10 (no class) |
| 113 | Apr 22 | Thu | Targeted review, weak topic 1 (part 1) |
| 114 | Apr 23 | Fri | Targeted review, weak topic 1 (part 2) |
| — | Apr 24 | Sat | Common Good Day |
| 115 | Apr 26 | Mon | Practice exam round 2 results — the six misses |
| 116 | Apr 27 | Tue | Targeted review, weak topic 2 |
| 117 | Apr 28 | Wed | Command-line tool fluency check |
| 118 | Apr 29 | Thu | Full topic sweep, Units 1-3 |
| 119 | Apr 30 | Fri | Full topic sweep, Units 4-5 |
| 120 | May 3 | Mon | Review logistics + Q&A; calculator/answer-sheet check |
| 121 | May 4 | Tue | Final review; light, confidence-building |

*AP Exam: Wednesday, May 5, 2027 (8:00 AM local).*

---

## Post-AP Activities (13 periods) — portfolio & career

| Period | Date | Day | Activity | Lesson file |
|--------|------|-----|----------|-------------|
| 122 | May 6 | Thu | Exam debrief: what surprised you, what you'd answer differently | U6-L01 |
| 123 | May 7 | Fri | CTF Session 6 debrief — network forensics | U6-L02 |
| — | May 8 | Sat | CTF Session 7 | — |
| 124 | May 10 | Mon | Portfolio assembly: what a cybersecurity portfolio actually is | U6-L03 |
| 125 | May 11 | Tue | Credential ladder: certs, degrees, and what employers really ask | U6-L04 |
| 126 | May 12 | Wed | Career paths: analyst, engineer, incident response, research | U6-L05 |
| 127 | May 13 | Thu | Log analysis debrief prep | U6-L06 |
| 128 | May 14 | Fri | Portfolio build day 1 — capstone writeup | U6-L07 |
| 129 | May 17 | Mon | The three-minute technical talk | U6-L08 |
| 130 | May 18 | Tue | Ethics and law — Taiwan's PIPL | U6-L09 |
| 131 | May 19 | Wed | OWASP Juice Shop debrief prep | U6-L10 |
| — | May 20-25 | | Thesis Week | — |
| — | May 22 | Sat | CTF Session 8 | — |
| 132 | May 26 | Wed | Portfolio build day 2 — polish, README | U6-L11 |
| 133 | May 27 | Thu | Portfolio peer review and revision | U6-L12 |
| 134 | May 28 | Fri | Portfolio presentations | U6-L13 |
| — | May 29 | Sat | Celebrate Seniors | — |
| — | May 30 | Sun | Commencement | — |
| — | May 31 - Jun 3 | | No school final exam (AP exam was May 5) |
| — | Jun 3 | | Summer Break dismiss @1pm |

### Optional enrichment — AP with Legacy+ Service (service-learning project) — NOT ADOPTED

Recorded as an available option, not scheduled. Source: https://apwithservice.org/resources.html
(formerly AP with WE Service, now run by Education+ / Legacy+ — an independent AP partner, not College Board)

**What it is.** A free service-learning sequence: students design and run a project that applies course content to a community issue, scored against the program's Recognition Rubric. Teaching modules exist for ~10 established AP courses; **there is no AP Cybersecurity module**. The usable pieces here are the course-agnostic ones:

- *AP with Legacy+ Service for ALL* — core module, designed to run standalone in any AP course
- *Recognition Rubric* — ready-made scoring for the project deliverable
- *Service Topics* + *Project Examples & Virtual Alternatives* — idea bank, includes remote/blended versions
- *4-week pacing guide* — fits the P122–P134 post-exam block (May 6–28) almost exactly

**Credential caveat (2026-27 onward).** No service-learning designation on AP score reports and no AP Digital Portfolio score submission. Students who meet the recognition requirements earn an Education+ certificate only. Do not describe this to students as AP recognition.

**Where it would fit.** Post-exam block as an alternative framing for one portfolio piece (U6-L03 / U6-L07), not as a new unit — 13 periods is available and the 4-week guide consumes ~8. Three students is close to the right size for a single project team.

**Candidate projects (cyber-specific).** Phishing / digital-safety workshop for a senior centre; password-manager + 2FA setup clinic for a local NGO; home-router and backup hygiene audit for a small business; secure-erase e-waste drive.

**Open question if adopted:** whether the project displaces the capstone writeup or sits beside it as a fourth artifact. Do not decide this in the calendar — it is a course-design call.

---

## Assessment Map (formative & summative)

**Summative (graded, weighted):**
- **Unit tests (📝):** Units 1-5, paper-based, ~45 min. Unit 1 Sep 28 · Unit 2 Nov 13 · Unit 3 Dec 14 · Unit 4 Jan 29 · Unit 5 Mar 22. → Quizzes/Assessments 25%
- **⚡ Graded HW quizzes:** every class period, 5-10 min, previous night's HW (due 20:30). → Quizzes/Assessments 25%
- **Full practice exam:** Apr 1 (all units, self-keyed over Spring Break). → diagnostic for AP review
- **GitHub lab submissions:** auto-graded via GitHub Classroom + Actions (Labs 40%)
- **Capstone project** (Mar 23-31): Projects 20%
- **Midterm (Jan):** 10% | no school final — AP Cybersecurity Exam (May 5, 2027) is the culminating assessment

**Formative (mostly ungraded, feedback only):**
- **Exit tickets:** 2-3 ungraded MCQs on every tech day
- **Mock MCQ Sprints:** pre-test paper days — U2 Nov 11, U3 Dec 10, U4 Jan 28, U5 Mar 18
- **FRQ Walk-Throughs with peer-scoring:** U2 P11, U3 P7, U4 P13, U5 P19
- **Peer review with rubrics** after every GitHub lab (peer-share component)
- **Pre-lab prediction worksheets** on every pre-lab paper day
- **Vocabulary drills, concept maps, current event analyses** throughout
- **Scenario-based activities** (1A-1E, 2A-2C, 3A-3C, 4A-4C, 5A-5C) from CED

*Notes:*
- *Buffer periods marked with *flex* are available for snow days, illness, or extended topics.*
- *All Scenario references (1A, 2A, etc.) refer to the CED's built-in scenarios.*
- *Lab activities use GitHub Classroom + code-server on the VPS + Actions; org: ivycollegiate-development.*
- *Adjust pacing based on actual student progress; Unit 5 has the most flexibility (6 flex days).*
- *Unit 3 is the tightest unit (20 periods, 0 flex) — if fall-back is needed, pull from Unit 5's flex before touching Unit 3 content.*
