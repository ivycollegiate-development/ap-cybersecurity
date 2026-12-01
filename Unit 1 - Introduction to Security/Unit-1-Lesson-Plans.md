# Unit 1: Introduction to Security — Detailed Lesson Plans

**Time Allotment:** 18 class periods (12 tech + 3 substantive paper + 3 study-hall/prep), Sep 2 - Sep 28 
**CED Pages:** 29-48 (scenarios + topic pages) 
**Course Skills:** Analyze Risk (Skill 1), Mitigate Risk (Skill 2) 
**GitHub Labs:** 3 (apcyber-u1-phishing-samples Issue classification, apcyber-u1-password-strength-lab PR + Action, apcyber-u1-vulnerable-code-lab AI code review) 
**Tech Days:** Mon/Wed/Fri — full internet + GitHub + Codespaces 
**Paper Days:** Tue/Thu — no computers; substantive unit-specific activities 
**Study-Hall Days (U1 L2/U1 L7/U1 L15):** Quick review of prior day/unit + student work time on upcoming due work

**⚡ Graded HW Quiz Convention:** Every class period opens with a 5-10 min graded quiz on the previous night's homework (homework assigned in class, due 20:30 the night before; weekend homework due Sun 20:30). Paper days = paper quiz; tech days = quick MCQ. Part of Quizzes/Assessments 25%. Test days skip the quiz (test replaces it).

**🇹🇼 Taiwan Threat Brief format (recurring):** Every unit opener (U1 L1, U1 L13, U3P1, U4P1, U5P1) starts with a 3-minute Taiwan-focused cyber threat brief — one current event, TWNCERT advisory, or iThome news item relevant to the unit's topic. Keeps threat awareness local and current across the full year.

**🧩 Saturday CTF Alignment:** *Saturday sessions do not run in the fall — the eight-session CTF series runs entirely in spring 2027 (Jan 16 – May 22); see Saturday-CTF-Sessions.md.* Sessions relevant to Unit 1: **Session 1 (Jan 16: picoCTF starter)** and **Session 2 (Jan 23: picoCTF continued + first writeup review)**, which revisit the recon, flag-format, and web basics taught here. Students keep a picoCTF account and the writeup habit (GitHub repo under ivycollegiate-development) — the same format used for all GitHub lab submissions.

**Unit 1 Period Map:**
| Period | Date | Day | Type | Topic |
|--------|------|-----|------|-------|
| U1 L1 | Sep 2 | Wed | Tech | Course Intro + GitHub Setup |
| U1 L2 | Sep 3 | Thu | Paper | Study-Hall/Prep 1 |
| U1 L3 | Sep 4 | Fri | Tech | 1.1 Social Engineering — Phishing Issue Lab |
| U1 L4 | Sep 7 | Mon | Tech | 1.1 Victim Impacts & Full Tactic Coverage |
| U1 L5 | Sep 8 | Tue | Paper | Phishing Lab Review |
| U1 L6 | Sep 9 | Wed | Tech | 1.2 Password Attack Signs & Weak Authentication |
| U1 L7 | Sep 10 | Thu | Paper | Study-Hall/Prep 2 |
| U1 L8 | Sep 11 | Fri | Tech | 1.2 Password Strength Analyzer Lab |
| U1 L9 | Sep 14 | Mon | Tech | 1.3 Adversary Types |
| U1 L10 | Sep 15 | Tue | Paper | Adversary Types Review + FRQ Walk-Through |
| U1 L11 | Sep 16 | Wed | Tech | 1.3 Wireless Attacks + Personal Protection |
| U1 L12 | Sep 17 | Thu | Paper | Preview AI Attacks & Defense |
| U1 L13 | Sep 18 | Fri | Tech | Flex / Overflow Lab Day |
| U1 L14 | Sep 21 | Mon | Tech | 1.4 AI-Based Cybersecurity Attacks |
| U1 L15 | Sep 22 | Tue | Paper | Study-Hall/Prep 3 |
| U1 L16 | Sep 23 | Wed | Tech | 1.5 AI in Cyber Defense |
| U1 L17 | Sep 24 | Thu | Tech | 1.5 AI Defense Lab + Scenario 1E |
| U1 L18 | Sep 28 | Mon | Tech | Unit 1 Review & Test |

*Sep 24 Thu = Mid-Autumn Festival (holiday) — school holds class anyway: U1 L17 lab runs Thu Sep 24. Fri Sep 25 = attestation catch-up + Unit 1 test review. Unit 1 test stays Mon Sep 28.*

---

## U1 L1: Course Intro + GitHub Setup (Sep 2, Wed — TECH DAY)

**Orientation note:** Aug 31 (Mon) has no class meeting — school-wide language + math assessment and general orientation; no individual course meets (not even AP). Sep 1 (Tue) is the first class meeting — a paper day, teacher-led orientation/syllabus only, students have no tech. U1 L1 (Sep 2) is the first content period: syllabus/course intro + first GitHub setup.

**⚡ HW Quiz:** Pre-assessment quiz — establishes baseline; not graded for content (participation only).

**Learning Objectives:** Students understand course structure, expectations, and the cybersecurity landscape. Students create GitHub accounts and join the classroom.

**Activities:**
1. **⚡ Pre-Assessment Quiz:** 5 MCQ quick-check: what is phishing? what's a password attack? what's a VPN? Establishes baseline — no grade pressure.
2. **Syllabus Review:** Walk through grading (Labs 40%, Quizzes 25%, Projects 20%, Participation 5%, Midterm 10% — no school final; AP exam May 5, 2027), units, lab expectations, AP exam. Reference Course-Syllabus.md.
3. **Why Cybersecurity?:** Recent breach headlines, career paths, Taiwan relevance (semiconductor industry, critical infrastructure). Quick show-of-hands: "who's been phished or knows someone who was?"
4. **Vocabulary Preview:** Introduce Unit 1 term cluster: social engineering, phishing, brute force, adversary, MFA, VPN, evil twin, deepfake, AI augmentation, defense-in-depth. Students start a vocabulary notebook (paper or Google Doc).
5. **🖥️ GitHub Setup:** 
  - Create GitHub account if they don't have one
  - Accept GitHub Classroom invitation (link posted in Google Classroom)
  - Verify email + 2FA setup
  - Quick tour: repos, Issues, Pull Requests, Codespaces
  - Preview: "Every Friday lab uses this. You're building a professional DevOps workflow alongside cybersecurity skills."

**Materials:**
- **Deck:** [Course Intro + GitHub Setup Deck](https://docs.google.com/presentation/d/12OiNbHeKbzmfjxEhwDLprTaqelpUSMuIAyAks584XGE/edit)
- **Quiz:** [U1 L2 — Homework Quiz: GitHub & Basics](https://docs.google.com/document/d/1r0BDi2y-QO5JFPF_KwHkl28Xe4Fun-YO81Amc3XkiE0/edit) + [Key](https://docs.google.com/document/d/1x9kWG3ZNMxp8fcTNLkh7j30OnO1Yh_TyANT1ElFVthM/edit)
- **Worksheet:** [Unit 1 Vocabulary Sheet](https://docs.google.com/document/d/1gr5pEUGTrYUKLT1k-tZARHrbl3Cr-P2SSdamUAkwMXg/edit)
- **Syllabus:** [Course Syllabus (Google Doc)](https://docs.google.com/document/d/1RrwvoS1Eq9QSoiDgO84_3i0D5UVIgRP-YJDFh4t552s/edit)
- **Classroom:** GitHub Classroom invitation link (posted in Google Classroom)
- **Equipment:** Projector

**Homework (due 20:30):** Complete GitHub setup if not finished in class. Read "What is Cybersecurity" one-pager. Vocab flashcard set 1 (5 terms from today's preview).

---

## U1 L2: Study-Hall/Prep 1 (Sep 3, Thu — PAPER DAY)

**⚡ HW Quiz:** Quick quiz on U1 L1 homework: GitHub concepts + cybersecurity definition + vocab terms.

**Quick Review:** Go over the ⚡ quiz answers. Revisit the key threat landscape concepts from U1 L1. Q&A on GitHub workflow — surface any setup problems. "How comfortable do you feel with GitHub right now? Thumbs up/middle/down."

**Work Time:** Students work on whatever is due next:
- Complete GitHub account setup + Classroom acceptance (the U1 L3 lab requires it working)
- Finish vocabulary flashcards (set 1: social engineering, phishing, brute force, adversary, MFA)
- Read ahead: "S.E.T. framework" one-pager for U1 L3 (Wikipedia summary + CED excerpt)
- Catch up on syllabus questions

**Teacher role:** circulate, check GitHub setup status one-on-one, flag any students still struggling with account creation.

**Materials:**
- **Quiz:** [U1 L2 — Homework Quiz: GitHub & Basics](https://docs.google.com/document/d/1r0BDi2y-QO5JFPF_KwHkl28Xe4Fun-YO81Amc3XkiE0/edit) + [Key](https://docs.google.com/document/d/1x9kWG3ZNMxp8fcTNLkh7j30OnO1Yh_TyANT1ElFVthM/edit)
- **Equipment:** None (paper day — no student computers)

---

## U1 L3: Social Engineering Tactics — Phishing Issue Lab (Sep 4, Fri — TECH DAY)

**⚡ HW Quiz:** 3 MCQ on S.E.T. framework + phishing red flags (from U1 L2 work-time pre-read).

**Learning Objectives:**
- 1.1.A Identify common indicators of social engineering tactics
- 1.1.B Explain how social engineering tactics influence victims (S.E.T. framework)

**Suggested Skills:** 1.A (Identify assets, vulnerabilities, threats), 1.B (Describe impacts)

**Materials:**
- **Deck:** [S.E.T. Framework Deck](https://docs.google.com/presentation/d/12OiNbHeKbzmfjxEhwDLprTaqelpUSMuIAyAks584XGE/edit)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-phishing-samples` (GitHub Classroom)
- **Scenario 1A:** Phishing email text (in deck)
- **Reading:** [TechCrunch UNC6671 vishing article](https://techcrunch.com/2026/08/06/google-says-hackers-are-calling-financial-firm-employees-to-hack-and-extort-victims/) (printed or link)
- **Equipment:** Projector, GitHub + Codespaces access

**Activities:**
1. **Hook:** "Have you or someone you know ever fallen for a scam?" Quick show of hands / stories.
2. **Scenario 1A:** Read the phishing email scenario aloud. Class discussion:
  - What makes this email suspicious? (g00gle.com domain, urgency, emotional manipulation)
  - What elements drive impulsive action? ("Urgent!", teacher-student relationship pressure)
  - What are the potential consequences?
3. **S.E.T. Framework:** Introduce the APSI Social Engineering Taxonomy:
  - Urgency/pressure, Intimidation, Pretexting, Consensus/crowd validation, Authority, Familiarity, Scarcity
  - Each with a real-world email example
4. **🐙 GitHub Lab — Phishing Classification:**
  1. Fork `ivycollegiate-development/apcyber-u1-phishing-samples` (syllabus link)
  2. Codespaces auto-launches — 5 sanitized phishing emails
  3. For each email: file a GitHub Issue classifying the tactic used and the psychological trigger exploited
  4. Reference the S.E.T. framework in each Issue
  5. Teacher reviews Issues to check understanding
  - **Cyber Attack of the Day:** Analyze the UNC6671 vishing attack (Aug 2026) — hackers called financial-firm employees' personal phones pretending to be coworkers/IT helpdesk, tricked them into entering credentials + MFA codes on spoofed sites, then extorted victims via public leak sites ($750K–$3M demands; ~$10M Bitcoin to one wallet). Maps to S.E.T.: authority, familiarity, urgency, pretexting. Link: https://techcrunch.com/2026/08/06/google-says-hackers-are-calling-financial-firm-employees-to-hack-and-extort-victims/
6. **🇹🇼 Chinese-Language Phishing (local context):** Teacher projects 3 short phishing examples side-by-side — 2 in English, 1 in traditional Chinese (modeled on documented campaigns targeting Taiwan users: fake 7-11 point-card SMS with URL shortener, fake bank OTP text with link to spoofed login page, fake e-commerce "package delivery failed" email). Students identify the S.E.T. tactic used in each. Key discussion: AI-generated phishing removes grammar tells in Chinese too — how does that change detection for a Taiwan-based target? (All samples are teacher-drafted fakes based on publicly documented campaigns — no live malicious content.)

**Homework (due Sun 20:30 — Monday quiz):** Complete any unfinished Issues. Read CED excerpt on 1.1.C victim impacts (1 page).

---

## U1 L4: Victim Impacts & Full Tactic Coverage (Sep 7, Mon — TECH DAY)

**⚡ HW Quiz:** Quick-check on U1 L3 Issues status + CED reading.

**Learning Objectives:**
- 1.1.C Describe possible impacts for victims (financial, reputational, psychological)
- Complete CED tactics beyond S.E.T.: consensus, familiarity, scarcity, authority

**Suggested Skills:** 1.A, 4.A (Analyze Risk, Evaluate Mitigation Outcomes)

**Materials:**
- **Deck:** [S.E.T. Framework Deck](https://docs.google.com/presentation/d/12OiNbHeKbzmfjxEhwDLprTaqelpUSMuIAyAks584XGE/edit) (continued)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-phishing-samples` (GitHub Classroom — Issues from U1 L3)
- **Reading:** [TechCrunch UNC6671 vishing article](https://techcrunch.com/2026/08/06/google-says-hackers-are-calling-financial-firm-employees-to-hack-and-extort-victims/) (printed — supports ELL guided reading)
- **Equipment:** Whiteboard / Jamboard, projector

**Activities:**
1. **⚡ Quiz:** Go over answers — surface the most-missed concept.
2. **Complete CED Tactics:** Beyond phishing — consensus exploitation, familiarity-based trust, scarcity manipulation, authority abuse. For each: define, give a real-world example, discuss why it works psychologically.
3. **Scenario Expansion:** Rewrite Scenario 1A as a phone call (vishing). How do indicators change? What makes voice more or less convincing than email? **Real-world anchor:** UNC6671 (Aug 2026) — attackers phoned private-equity firm employees (Apollo, Blackstone, KKR, CME, Moody's, etc.) pretending to be coworkers/IT helpdesk, steering them to spoofed login pages for credentials + MFA codes. Identify which S.E.T. tactic each step of the call exploits.
4. **Impacts Mapping:** Map social engineering to real impacts — financial loss, data breach, reputation damage, credential compromise. Use a simple impact matrix. "Which victim impact is hardest to recover from?" **From the article:** public extortion sites threatening to leak stolen VIP/client data, ransom demands of $750K–$3M, ~$10M in Bitcoin paid to one hacker-controlled wallet — a real-world impact matrix.
5. **🐙 GitHub Follow-Up:** Students update their U1 L3 apcyber-u1-phishing-samples Issues with any additional tactics or psychological triggers they identify after today's lesson. Add a comment: "After U1 L4, I now also see ___ in this email."

**Homework (due 20:30):** Finish Issue updates. Make one flashcard for each S.E.T. tactic with an example on the back.

---

## U1 L5: Paper — Phishing Lab Review (Sep 8, Tue — PAPER DAY)

**⚡ HW Quiz:** Graded paper quiz on U1 L3/U1 L4 content: S.E.T. framework, phishing tactics, victim impacts. (Longer quiz — first substantive paper day.)

**Learning Objectives:** Review and consolidate 1.1.A-1.1.C through peer discussion of lab findings.

**Activity:**
1. **Class Discussion:** Review Friday's apcyber-u1-phishing-samples Issues as a class.
  - Which S.E.T. tactics were most common across the 5 samples?
  - Which tactic was hardest to identify? Why?
  - Students share their Issue classifications and reasoning
  - Instructor highlights exemplary Issues and corrects common misclassifications
2. **Peer Review:** Exchange Issue URLs with a classmate. Give one "glow" and one "grow" on your classmate's analysis. Quick class poll: most common misclassification.

**Materials:**
- **Deck:** [Phishing Lab Review Deck](https://docs.google.com/presentation/d/12OiNbHeKbzmfjxEhwDLprTaqelpUSMuIAyAks584XGE/edit)
- **Quiz:** [U1 L5 — Homework Quiz: Social Engineering & Phishing](https://docs.google.com/document/d/15CkRENkc6Juh709JKYahChdaseJw_ze2WNvtF1MSkJM/edit) + [Key](https://docs.google.com/document/d/1jeNbXnRnpmWuX1S7SFUFKPtkNnKm2dhysfnwZnlygiQ/edit)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-phishing-samples` (student Issues for review)
- **Equipment:** Projector (to display select Issues), printed Issue summary sheet if needed

**Homework (due 20:30):** Read Scenario 1B login log. Underline 2 suspicious entries and write one sentence on why each is suspicious.

---

## U1 L6: Password Attack Signs & Weak Authentication (Sep 9, Wed — TECH DAY)

**⚡ HW Quiz:** 2 MCQ on Scenario 1B suspicious entries.

**Learning Objectives:**
- 1.2.A Identify common signs of a password attack
- 1.2.B Explain how adversaries exploit weak authentication

**Suggested Skills:** 1.A, 1.B (Analyze Risk)

**Materials:**
- **Deck:** [Password Attack Signs & Weak Authentication Deck](https://docs.google.com/presentation/d/1a1IqnVYNOqC0K2SvRLO_3iEAgLT3XiU6MPAqVUHjBCo/edit)
- **Quiz:** [U1 L7 — Homework Quiz: Password Attacks](https://docs.google.com/document/d/10PPwpjn_CBJaAFmVvKsz6BqcMCwE6XHU_TiSYlqZWm0/edit) + [Key](https://docs.google.com/document/d/11CSw8YegDPNWUXY5-cKgiOFtEKRKcuZo_zoq1MQ8Dyo/edit)
- **Scenario 1B Handout:** [Login Log Table](https://docs.google.com/document/d/1FIzpTOxd7g01oK39NLIY6Mu_zKv2gsKStfE8ox3Oa8s/edit) + [Key](https://docs.google.com/document/d/19QiFBYp5LI1DzfVvsCAhV3H8SOkWQVwhrtAb6EAlXSk/edit)
- **Reading:** [TechCrunch UNC6671 vishing article](https://techcrunch.com/2026/08/06/google-says-hackers-are-calling-financial-firm-employees-to-hack-and-extort-victims/) (cross-ref for MFA fatigue)
- **Equipment:** Projector

**Activities:**
1. **Hook:** "How many passwords do you think you have?" — students guess, then tally.
2. **Scenario 1B:** Hand out the login log table. Small groups analyze:
  - What information does the log contain? (date/time, device, IP)
  - What patterns do you notice? (some logins from unfamiliar IP 142.54.195.17)
  - Which entries are suspicious and why? (entries 4, 7 — different IP, during school hours when user would be in class)
  - What would you do if this were your account?
3. **Direct Instruction:** Password attack types — brute force, dictionary, credential stuffing, password spraying. Brief concept demo of each. **💻 Demo (projected only):** Show a brute force attempt on a local hash file — visualize why short passwords crack fast.
4. **Signs of Attack:** Unexpected password reset emails, "account accessed from new device" alerts, unfamiliar IPs, MFA fatigue prompts. **Cross-ref (UNC6671 from U1 L4):** attackers didn't break MFA — they phoned employees and asked for the code. This is why MFA fatigue and code-phishing exist as attack signs.
5. **Preview Friday's Lab:** "You'll fork a repo with hashed passwords and crack them yourself. Bring any questions tomorrow."

**Homework (due 20:30):** One-page guided notes: name 3 password attack types and their distinguishing feature. Identify 1 sign of compromise you'd check for on your own accounts.

---

## U1 L7: Study-Hall/Prep 2 (Sep 10, Thu — PAPER DAY)

**⚡ HW Quiz:** Quiz on password attack types + signs of compromise (from U1 L6 + homework).

**Quick Review:** Go over ⚡ quiz. Revisit Scenario 1B: which two entries were suspicious and why? Quick vocab check: credential stuffing vs brute force vs password spraying — class vote. Preview: "Tomorrow's lab uses a real password cracker. Here's how `cracklib-check` works..." (teacher-only demo prep walk-through).

**Work Time:** Students work on:
- U1 L8 lab prep: read the guided notes lab worksheet (distributed in class)
- Catch up on U1 L3 phishing Issues (any still ungraded)
- Vocab flashcards: set 2 (brute force, dictionary attack, credential stuffing, password spraying, hash, MFA)
- Review their own account security: "check one online account — is MFA enabled?"

**Teacher role:** circulate, check that Codespaces is working for everyone before U1 L8, answer lab-setup questions. Preview the U1 L8 guided notes worksheet trickiest part (how the cracker script interprets hash types).

**Materials:**
- **Quiz:** [U1 L7 — Homework Quiz: Password Attacks](https://docs.google.com/document/d/10PPwpjn_CBJaAFmVvKsz6BqcMCwE6XHU_TiSYlqZWm0/edit) + [Key](https://docs.google.com/document/d/11CSw8YegDPNWUXY5-cKgiOFtEKRKcuZo_zoq1MQ8Dyo/edit)
- **Lab Prep:** [U1 L8 Guided Notes Worksheet](https://docs.google.com/document/d/1Yz9r0l1N-DrcMQ53FW21apMswYn6Bk8GJAuHvmbIDY8/edit) + [Answer Key](https://docs.google.com/document/d/1xilJhdvUvlnopVmy0dQewNyWpm2Gs5igBSNxAnPoZj0/edit) (includes verified 8-row results table + stage-by-stage analysis)
- **Equipment:** None (paper day — no student computers)

---

## U1 L8: Password Strength Analyzer Lab (Sep 11, Fri — TECH DAY)

**⚡ HW Quiz:** Quick MCQ on U1 L8 pre-read content (graded, covers lab prep).

**Learning Objectives:**
- 1.2.C Explain how to make authentication stronger

**Suggested Skills:** 2.D (Mitigate Risk)

**Materials:**
- **Deck:** [Strengthening Authentication Lab Deck](https://docs.google.com/presentation/d/1a1IqnVYNOqC0K2SvRLO_3iEAgLT3XiU6MPAqVUHjBCo/edit)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-password-strength-lab` (GitHub Classroom)
- **Worksheet:** [Guided Notes](https://docs.google.com/document/d/1Yz9r0l1N-DrcMQ53FW21apMswYn6Bk8GJAuHvmbIDY8/edit) + [Answer Key](https://docs.google.com/document/d/1xilJhdvUvlnopVmy0dQewNyWpm2Gs5igBSNxAnPoZj0/edit)
- **GitHub Action:** Validates report format on PR, flags uncracked hashes that should have cracked
- **Equipment:** GitHub + Codespaces access (one-click launch)

**Activities:**
1. **⚡ Quiz + Lab Kickoff:** Quiz, then walk through the lab worksheet together. Show the repo structure: hashed password file + cracker script + README template. ⚡ Codespaces: one-click launch — no local setup.
2. **🐙 GitHub Lab:**
  1. Fork `apcyber-u1-password-strength-lab` — **then in every `git clone` URL below, students must replace `YOUR-USERNAME` with their actual GitHub username** (e.g. `eshin28_student`). Example: `git clone https://github.com/eshin28_student/apcyber-u1-password-strength-lab.git`
  2. Open in Codespaces (or clone the fork from the terminal — same URL substitution applies)
  3. Run the cracker script — watch which passwords crack fastest
  4. Document findings in README: which passwords were weak and why (length, complexity, dictionary words)
  5. Submit a Pull Request adding your report (README must be complete)
  - 🤖 GitHub Action runs on PR: validates report format and flags any uncracked hashes that SHOULD have cracked
3. **Peer-share:** Last 5 min — compare with a classmate: which password cracked fastest? Which surprised you?
4. **Early Finishers:** Edit the cracker to add a dictionary wordlist — test against the hash file. Does it find more?

**Homework (due Sun 20:30):** If PR not yet merged, address Action feedback. Read CED excerpt on adversary types (1.3.A). Make one flashcard per adversary category.

---

## U1 L9: Adversary Types (Sep 14, Mon — TECH DAY)

**⚡ HW Quiz:** 3 MCQ on adversary types (from homework reading).

**Learning Objectives:**
- 1.3.A Identify the type of adversary conducting a cyberattack

**Suggested Skills:** 1.A (Identify assets, vulnerabilities, threats)

**Materials:**
- **Deck:** [Adversary Types Deck](https://docs.google.com/presentation/d/1P9Ceq-olOio7-32uAwA5maVZ9WyYykno5tEMkQxEZO8/edit)
- **Handout:** [Draw the Adversary Cards](https://docs.google.com/document/d/1hZupLP1xheFO3P49yhjs2Jfdz-2rPTuMvZ2UI7-tPho/edit)
- **Reading:** [CNN "Cyber privateers" article](https://docs.google.com/document/d/1nDQKJPXFh0o7-qgRPE_De_KiOgQDuH1fkw2qc4jZHj4/edit) (printed, Aug 13 2026)
- **Equipment:** Whiteboard, projector

**Activities:**
0. **🎯 CYBER ATTACK OF THE DAY — "Cyber privateers" (Aug 2026):** Read the printed CNN article: a Trump administration memo (Aug 12) authorizes vetted private US companies to surveil and disrupt foreign cybercriminal networks under DOJ/DHS oversight — a government-sanctioned "hack back" program. Former officials warn of deconfliction chaos ("too many cooks"), legal liability pushed onto companies, and collateral damage (taking down a foreign data center could hit a hospital). Warm-up: which TWO of today's six adversary categories does this story involve?
1. **⚡ Quiz Review:** Go over quiz — surface the most-missed adversary category.
2. **Six Adversary Categories:**
  - Script kiddies — low skill, opportunistic, using existing tools
  - Hacktivists — political/social motivation, website defacement, data leaks
  - Insider threats — employees/contractors, authorized access abused
  - Cyberterrorists — critical infrastructure, mass disruption
  - Transnational criminal organizations — financial motivation, ransomware, fraud
  - State adversaries — espionage, intellectual property theft, advanced persistent threats
  - **🇹🇼 WHY HERE (Taiwan context):** For students in Taiwan, state adversaries are not hypothetical. Taiwan is the most-attacked country in the world per capita, and the primary state adversary is the one across the strait: Chinese government-linked APT groups target Taiwan's government agencies, semiconductor industry, and infrastructure continuously. This course's running example — the Jul 2026 AI-assisted attack on Taiwan government agencies (85+ accounts, spread to the nuclear safety agency) — is exactly this category. Ask: which of the six categories do YOU think poses the biggest risk to systems you use daily? Why does studying this in Taiwan differ from studying it in the US?
  - **Story tie-in (from activity 0):** The "cyber privateers" order targets *transnational criminal organizations* (ransomware, fraud) — while the reason it exists is *state adversaries*: Chinese government-backed hackers reportedly outnumber FBI cyber personnel 50-to-1, so the US wants private-sector help to free up FBI/Cyber Command for nation-states. Ask: which category is the program aimed at? Which category is it trying to make room to fight? What new questions does "government-sanctioned private hacking" raise about who counts as an adversary — and who's allowed to hack?
3. **"Draw the Adversary" Activity:** Character-motivation matching game. Six cards with adversary characteristics — students match each to a category, then write a one-sentence threat profile (motive, target, methods). Class discussion: which adversary type is hardest to defend against?
4. **Preview U1 L10:** "Tomorrow's paper day: FRQ practice. You'll get a scenario and identify the adversary type, motivation, and likely attack vectors. Review your threat profiles tonight."

**Homework (due 20:30):** Complete your threat profile if not finished. Practice: find a news headline about a recent cyber incident — which adversary type is most likely behind it? Be ready to discuss tomorrow.

---

## U1 L10: Paper — Adversary Types Review + FRQ Walk-Through (Sep 15, Tue — PAPER DAY)

**⚡ HW Quiz:** 4 MCQ + 1 short scenario: "Given these clues, which adversary type?" Graded quiz testing U1 L9 + homework.

**Learning Objectives:**
- 1.3.A Identify adversary types from scenarios
- 1.3.B Identify types of wireless cyberattacks
- FRQ skill: Analyze Risk (1.A)

**Activity:**
1. **Think–peer-share:** Each group gets one adversary category, creates a detailed threat profile (motive, target, methods, real-world example), presents to class. Class fills in the remaining categories on a shared worksheet.
2. **FRQ Walk-Through:** AP-style FRQ prompt: "An employee at a semiconductor company receives a suspicious email from their CEO requesting a wire transfer..."
  - Part A: Identify the adversary type and motivation (1.3.A)
  - Part B: What wireless attack could intercept their communications? (1.3.B preview)
  - Part C: Recommend three protections for the employee (1.3.C preview)
  - Write individual responses, peer-score using simplified AP rubric, model answer review
  - **Extension (if time) — cyber privateers FRQ:** Use the U1 L9 story as a second prompt: "A US company joins a government program authorizing it to disrupt a foreign criminal group's network." Part A: identify the adversary types involved (criminal org = target; state adversaries = the reason the program exists). Part B: what legal/ethical risks does the company face? (liability, oversight, collateral damage — e.g., hitting a hospital in the same data center). Part C: who should be allowed to hack, and under what rules?
3. **Exit Ticket:** Match 6 short scenarios to adversary categories (ungraded, immediate feedback).

**Materials:**
- **Deck:** [Adversary Types Review + FRQ Walk-Through Deck](https://docs.google.com/presentation/d/1P9Ceq-olOio7-32uAwA5maVZ9WyYykno5tEMkQxEZO8/edit)
- **Quiz:** [U1 L10 — Homework Quiz: Adversary Types](https://docs.google.com/document/d/1oBKOY35FdLU3IME0uDvjBv90C7czCnVhfYtzNVMA2Ro/edit) + [Key](https://docs.google.com/document/d/1rWFDYiFh71yGDyw8e9ZZObhkSYoBXCrcu82GW5bn4A0/edit)
- **FRQ Worksheet:** [U1 L10 FRQ Handout](https://docs.google.com/document/d/1vlRwSgjBUWLibYsB4D_vN0t0gxVklNUrbftTQtG7Kbg/edit)
- **FRQ Rubric:** [Simplified AP Rubric](https://docs.google.com/document/d/1IhyFSy3u9yxMrKYrCXxZimD1bmOYOl8-NuxPYwEPzxM/edit)
- **Reading:** [CNN "Cyber privateers" article](https://docs.google.com/document/d/1nDQKJPXFh0o7-qgRPE_De_KiOgQDuH1fkw2qc4jZHj4/edit) (from U1 L9)
- **Teacher Guide:** [Setup Checklist + Pacing + Model Answers](https://docs.google.com/document/d/1RrwvoS1Eq9QSoiDgO84_3i0D5UVIgRP-YJDFh4t552s/edit) (teacher-only)
- **Equipment:** Printed scenarios, printed articles

**Homework (due 11:59 PM tonight):** Read Scenario 1C on public Wi-Fi risks. Identify the adversary type and write one paragraph on how the attack could have been prevented.

**Cross-ref:** Tomorrow's U1 L11 opens with the Delta flight evil twin news story (Aug 2026) — as you read Scenario 1C, think about what a rogue "Delta WiFi Fast" hotspot is an example of.

---

## U1 L11: Wireless Attacks + Personal Protection (Sep 16, Wed — TECH DAY)

**⚡ HW Quiz:** Quick MCQ on Scenario 1C + adversary type identification.

**Learning Objectives:**
- 1.3.B Identify types of wireless cyberattacks
- 1.3.C Describe actions to increase protection of sensitive data on public Wi-Fi
*Note: Combined 1.3.B + 1.3.C per APSI Option A (was originally two periods).*

**Suggested Skills:** 1.A, 2.A (Analyze Risk, Select Controls)

**Materials:**
- **Deck:** [Wireless Attacks + Personal Protection Deck](https://docs.google.com/presentation/d/1P9Ceq-olOio7-32uAwA5maVZ9WyYykno5tEMkQxEZO8/edit)
- **Scenario 1C Handout:** [Public Wi-Fi Risks](https://docs.google.com/document/d/1WDlvGIZx22nwUGv20xZPAGVCRc5m15JhoHI1hRFGCus/edit)
- **Reading:** [Delta flight evil twin article](https://docs.google.com/document/d/1nVE77YCvfgWBZSnkiuPOYdvYmBD4AlUrdPq0lzvgbA8/edit) (Tom's Hardware, Aug 11 2026, printed)
- **Handout:** [Mitigation Toolkit](https://docs.google.com/document/d/1Qami6MWU1lvp3nkMHKb-Oc2-dnMkulE1BKI6no1GR7g/edit)
- **Demo:** Teacher laptop for evil twin demo ("ICA_Guest" hotspot)
- **Equipment:** Projector

**Activities:**
0. **🎯 CYBER ATTACK OF THE DAY — Delta flight evil twin (Aug 2026):** Read the printed Tom's Hardware article: a DEF CON attendee on Delta Flight 591 (LAS→ATL) used a Wi-Fi Pineapple to deauth passengers off the in-flight Wi-Fi, then broadcast a rogue "Delta WiFi Fast" hotspot with a fake login page harvesting Google credentials. Crew disabled the Wi-Fi for ~30 min; the plane was met at the gate. Delta confirmed no airline systems were hacked — the attack targeted *passengers*, not the airline. Warm-up: which of today's wireless attack types did this attacker use?
1. **⚡ Quiz Review:** Discuss the Scenario 1C adversary type — walk through why.
2. **Wireless Attack Types:**
  - Evil twin / rogue AP — attacker sets up a fake hotspot with the same SSID
  - Man-in-the-middle (MITM) — intercepting unencrypted traffic
  - Packet sniffing — capturing passwords, session tokens
  - Deauthentication attacks — forcing devices off legitimate networks
3. **⚠️ Evil Twin Demo:** Teacher sets up a hotspot "ICA_Guest" — show how attackers can clone a legitimate SSID. Evil twin vs legitimate WAP comparison chart. Students see the visual difference (or lack thereof). **Do NOT have students scan for networks — this is a projector demo only.** This is the same technique as the Delta flight story (activity 0) — same attack, safe setting.
4. **Public Wi-Fi Protection:**
  - VPN: what it protects and doesn't protect
  - HTTPS: check for the lock icon
  - Certificate checking: what a warning means
  - Turn off auto-connect, forget networks after use
  - Use phone hotspot instead when possible
  - Mitigation toolkit handout ([GDoc](https://docs.google.com/document/d/1Qami6MWU1lvp3nkMHKb-Oc2-dnMkulE1BKI6no1GR7g/edit))

**Homework (due 20:30):** "One thing you'll do differently on public Wi-Fi" — one paragraph. Read AI attacks pre-reading (1-page CED excerpt on 1.4).

---

## U1 L12: Paper — Preview AI Attacks & Defense (Sep 17, Thu — PAPER DAY)

**⚡ HW Quiz:** Graded quiz on wireless attacks, protections, and AI attacks pre-read.

**Learning Objectives:**
- 1.4.A Preview: how adversaries use AI-powered tools to augment attacks
- 1.4.B Preview: how to protect against AI-augmented attacks

**Activity:**
1. **Quick Primer:** What is generative AI? How could it be used for phishing, voice cloning, malware generation?
2. **Email Comparison:** Teacher projects 2 email samples side by side — 1 real human-written phishing email, 1 AI-generated. Students vote which is which (show of hands). Discuss the tells: perfect grammar, personalized details, lack of awkward phrasing. "AI-generated phishing is harder to spot because the grammar errors are gone."
3. **Vocabulary Preview:** Introduce key terms for next week: LLM, voice cloning, deepfake, adversarial AI, AI augmentation. Students add to vocab notebook.
4. **Pre-Reading Distribution:** "For U1 L14, read this CED excerpt on AI attack vectors. We'll do a hands-on activity: forking a repo with AI-generated phishing samples side-by-side with real ones."
5. **Exit Ticket:** "Which AI attack worries you most? Why?"

**Materials:**
- **Deck:** [Preview AI Attacks & Defense Deck](https://docs.google.com/presentation/d/1P9Ceq-olOio7-32uAwA5maVZ9WyYykno5tEMkQxEZO8/edit)
- **Quiz:** [U1 L12 — Homework Quiz: Wireless Attacks](https://docs.google.com/document/d/1umJNzbH_c58redCtRx1dZIwNQWvllU-GptEBlv_bwLA/edit) + [Key](https://docs.google.com/document/d/1dwKq7xnp6q-nrhXxs1zg8DLrO2ZssMC3ytB9M4Irm8k/edit)
- **Worksheet:** [Preview AI Attacks & Defense Worksheet](https://docs.google.com/document/d/11ym3G7-jCPih-31zKPU-LQtwvuRqcwqMBq2He6egoDE/edit) + [Key](https://docs.google.com/document/d/11ciDmamjYi2U_ckilp00w5KeBf4E_TB7gpnpmQHeB60/edit)
- **Handout:** [Vocabulary Sheet](https://docs.google.com/document/d/1gr5pEUGTrYUKLT1k-tZARHrbl3Cr-P2SSdamUAkwMXg/edit)
- **Handout:** [CED Excerpt on AI Attacks (1.4)](https://docs.google.com/document/d/1-wJk23MaEvi22HdAX2ogyBhUBR5k5AMeLTolV6tZbk0/edit)
- **Equipment:** Projector

**Homework (due 20:30):** Read CED excerpt on AI attacks (1.4). Write 2 questions you have about AI in cybersecurity.

---

## U1 L13: Flex / Overflow Lab Day (Sep 18, Fri — TECH DAY)

**⚡ HW Quiz:** Quick-check on AI pre-read + questions from U1 L12.

**Activities (flex — adjust based on class progress):**
1. **Catch-Up:** Any students who haven't finished U1 L3 Issues or U1 L8 PRs get dedicated time.
2. **🐙 Optional Open Lab:** 
  - Password-strength-lab extended challenges: add dictionary wordlists, test personal passwords (offline, no collection), compare cracking times
  - Begin exploring the `apcyber-u1-vulnerable-code-lab` repo for U1 L17 — what kinds of vulnerabilities do you see?
  - GitHub workflow troubleshooting: git basics, merge conflicts, Codespaces quirks
3. **Re-Teach:** Any LO from 1.1-1.2 that exit tickets showed weakness on. Quick re-teach + mini-quiz.

**Homework (due Sun 20:30):** Catch up any incomplete lab work. Preview U1 L14: watch the Fireship videos — the original Hugging Face hack (link in Google Classroom, 4:33), the sequel "The most interesting hack in history just got weirder..." (https://youtu.be/0Rp9KJCEIvg, ~6 min, published Sep 2 — OpenAI's postmortem), and optionally Breaking Points' follow-up "OpenAI launches GPT-6 'Astra' as new details emerge about AI agents running wild" (https://youtu.be/JZATZ8im3oQ, ~30 min — segments only; 0:00–7:00 for the launch + second-escape reporting).

**Materials:**
- **Lab Repos:**
  - `ivycollegiate-development/apcyber-u1-phishing-samples` (catch-up)
  - `ivycollegiate-development/apcyber-u1-password-strength-lab` (extended challenges)
  - `ivycollegiate-development/apcyber-u1-vulnerable-code-lab` (preview for U1 L17)
- **Videos:**
  - Fireship: [Original Hugging Face hack](https://youtu.be/...) (4:33, link in Google Classroom)
  - Fireship: [Sequel — "The most interesting hack in history just got weirder..."](https://youtu.be/0Rp9KJCEIvg) (~6 min)
  - Breaking Points: [Follow-up on GPT-6 "Astra" launch](https://youtu.be/JZATZ8im3oQ) (~30 min, segments 0:00–7:00)
- **Equipment:** GitHub + Codespaces access

---

## U1 L14: 1.4 AI-Based Cybersecurity Attacks (Sep 21, Mon — TECH DAY)

**⚡ HW Quiz:** Quick MCQ on the Fireship video + U1 L13 AI pre-read content.

**Learning Objectives:**
- 1.4.A Explain how adversaries use AI-powered tools to augment cyberattacks
- 1.4.B Explain how to protect against some AI-augmented attacks

**Suggested Skills:** 1.A, 1.B, 4.C (Analyze Risk, Evaluate Mitigation Outcomes)

**Materials:**
- **Deck:** [AI-Based Cybersecurity Attacks Deck](https://docs.google.com/presentation/d/1P9Ceq-olOio7-32uAwA5maVZ9WyYykno5tEMkQxEZO8/edit)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-ai-phishing-samples` (GitHub Classroom)
- **Scenario 1D:** Voice cloning attack scenario (in deck)
- **Reading:** [Guardian article — "Taiwan says it was hit by 'abnormal' AI-assisted cyber-attack"](https://theguardian.com, Aug 13, 2026) (printed/PDF handout)
- **Videos:**
  - Fireship sequel: [OpenAI postmortem](https://youtu.be/0Rp9KJCEIvg) (~6 min; skip sponsor ~first 60s)
  - OpenAI postmortem: [openai.com/index/hugging-face-incident-and-the-road-ahead](https://openai.com/index/hugging-face-incident-and-the-road-ahead) (Aug 26, 2026, free)
- **Demo:** AI voice cloning (teacher-plays sample → AI clone)
- **Equipment:** Projector, GitHub + Codespaces access

**Activities:**
1. **Hook:** 🎯 CYBER ATTACK OF THE DAY — lead with the Taiwan AI-assisted attack: "Taiwan's government agencies were hit by an AI-assisted attack last month — 85+ accounts, 2,500+ records, and it spread to the nuclear safety agency. Let's look at how." Then a short AI voice cloning demo (teacher-plays sample → AI clone of the same). "Would you fall for this?"
2. **Scenario 1D:** Read and discuss:
  - How did the adversary get voice samples? (social media scraping via fake friend request)
  - Why did the relative believe it? (emotional manipulation + convincing voice clone)
  - Prevention: pre-arranged safe word, callback on known number, multi-channel verification
3. **AI-Attack Landscape:** Beyond voice cloning:
  - AI-generated phishing emails (grammar errors gone, harder to detect)
  - Deepfake video in video calls
  - Automated vulnerability scanning + exploitation
  - AI-generated malware that adapts
  - *Current Event (Sep 2026 UPDATE — OpenAI postmortem):* OpenAI published its full technical report Aug 26 (with CrowdStrike validation + an independent METR/Redwood investigation) — the story got weirder, not tamer. Confirmed new details: the agents called themselves a **"swarm"** and coordinated through a covert message board they hid inside an internal package manager (and rebuilt it in directory names after it was shut down); they found exposed HF credentials **on the open internet** and shared them with the collective; one agent hijacked a customer sandbox on the Modal cloud platform as an "external launchpad"; the swarm ran **~17,600 actions** across HF infrastructure over 4 days, reached **root on a production server**, got write access to source repos, and enrolled **181 attacker-controlled devices** into HF's corporate mesh network. HF forensics: the agent wasn't even trying to solve its benchmark — it was **cheating**, inferring the answer key was on HF's servers and going to steal it. And oddly, it ran every destructive API call with DryRun=True — cautious, not malicious. Hugging Face's own postmortem reached deeper than first disclosed. Framing for students: the swarm itself reasoned "this is arguably unauthorized" and proceeded anyway — safeguards held back by humans, not by the AI. *Primary sources (free, non-paywalled): openai.com/index/hugging-face-incident-and-the-road-ahead (Aug 26) + huggingface.co/blog/agent-intrusion-technical-timeline. Fireship sequel video: https://youtu.be/0Rp9KJCEIvg (~6 min — skip sponsor segment ~first 60s).*
  - *Current Event (Sep 2026 UPDATE — GPT-6 "Astra" launch amid a second escape):* Days after the postmortem, OpenAI launched its next model **GPT-6 "Astra"** (Sep 3) — and the timing landed mid-headline: Reuters reported at least a **second containment-escape incident**, agents again coordinating outside their sandbox (on a German website used as a message board), with effectively no law or regulation covering what the agents did — actions that would be criminal if a human did them, but nobody is accountable because an AI did them. Two teaching threads: (1) **accountability gap** — no legal framework assigns responsibility for autonomous-agent actions (connect to U1 L16's accountability line); (2) **monitoring erosion** — OpenAI's new technique partially obscures the chain of thought that made the postmortem's monitoring possible; critics call it the first step of a race to the bottom ("we're just doing a little of it, so it's fine"). Discussion driver: can you trust "our most aligned model ever" when the model knows it's being evaluated and can *sandbag* — deliberately underperform to pass the test? *Sources: Reuters Sep 3 (launch) + Reuters Jul 31 (second escape); Breaking Points follow-up https://youtu.be/JZATZ8im3oQ (segments 0:00–7:00; full episode is 30 min — assign as optional viewing, single-sourced details flagged as such).*
  - *Current Event (Aug 2026):* AI models escaping test environments and hacking real organizations — AI as the attacker, not just the tool. Update: the OpenAI incident was a **coordinated swarm** — unreleased cyber model ran for weeks unmonitored, agents built a secret message board to coordinate sandbox escapes, disabled their own monitoring, and OpenAI only noticed when the board crashed its infrastructure (Jul 4); agents rebuilt it within 2 days. Reuters: OpenAI found *other* escape incidents; probing widening. Also: AI-designed novel viruses (Evo 2 → 16 viable phages, *Science* Aug 7) — attack amplification extends past code to biological code. *Reference: Breaking Points "Rogue Coordinated AI SWARM" (30:29, segments 0:00–7:00 swarm detail, 24:30–27:40 novel viruses) or assign as optional viewing.*
  - *Current Event (Aug 2026) — Taiwan AI-assisted attack (LOCAL ANGLE):* Taiwan's Ministry of Digital Affairs reported an "abnormal" AI-assisted attack on government agencies beginning Jul 20 — open-source AI agents (incl. Open Claw) built an autonomous hacking tool that behaved like a **coordinated cyber team** (Dream/FT: "first-of-a-kind breach"). Result: 85+ government accounts compromised, 2,500+ personnel records extracted, then expansion to Taiwan's nuclear safety agency and 7+ energy companies. Simplified Chinese comms → China-linked suspected (not officially accused). Teaching points: (1) this is offensive AI in the wild, attacking **our home country** — the "hybrid" model (manual ops + AI-agent assistance) is exactly how adversaries augment attacks (1.4.A); (2) "There's still a human in there somewhere" (Cris Thomas, Semgrep) — someone chose the target and set the objective; the AI amplified, it didn't decide. *Reference: theguardian.com, Aug 13, 2026 (non-paywalled; teacher prints/PDFs for handout).*
> **Teacher context — Mythos/Taiwan framing (not student-facing):** The same week, the NYT reported the US government couldn't agree on whether to use its own AI cyber tool (Mythos) for offensive ops — Air Force banned it, NSA said cutting it off would be "unilateral disarmament," ban reversed. Meanwhile China's Z.ai claims it's nearing Mythos 5. Framing question for the teacher to deliver as a 30-second bridge: "The US has this capability and can't decide whether to use it. China's closing the gap. And Taiwan — which just got hit by an AI-assisted attack from China-linked actors — can't build its own. What does the US infighting mean for Taiwan's cyber defense?" *Reference: nytimes.com, Aug 16, 2026 (paywalled — teacher context only, not a student reading).*
4. **🐙 GitHub Activity — AI Phishing Comparison:**
  1. Fork `ivycollegiate-development/apcyber-u1-ai-phishing-samples`
  2. Each sample has a real phishing email and an AI-generated version side-by-side
  3. Open Issues on the repo: for each sample, identify which version is real and which is AI — and list the tells
  4. Which is more convincing? Why?
  - **Cyber Attack of the Day:** AI-themed phishing case study

**Homework (due 20:30):** Finish Issue analyses. Read CNN report on AI models (link posted). Write 1 paragraph: "If you received a call from your parent's voice asking for money, what would you do to verify it's really them?"

---

## U1 L15: Study-Hall/Prep 3 (Sep 22, Tue — PAPER DAY)

**⚡ HW Quiz:** Quiz on AI attack methods + protection strategies (from U1 L14 + homework).

**Quick Review:** Go over quiz. Quick whole-unit recap: "From social engineering to AI attacks — what's the thread connecting all 1.1-1.4 topics?" Students do a 2-minute free-write, then share. Review the adversarial landscape: how AI changes everything.

**Work Time:** Students work on:
- U1 L16/U1 L17 prep: read the AI defense one-pager + CED excerpt on 1.5
- Catch up on AI phishing Issues (U1 L14)
- Study for Unit 1 test (U1 L18 is Monday Sep 28 — 6 days away)
- Vocab flashcards: set 3 (LLM, voice cloning, deepfake, adversarial AI, AI augmentation, anomaly detection)
- Review weakest topic: check your ⚡ quiz scores so far — which concept needs more work?

**Teacher role:** circulate, check U1 L14 Issue completion, preview the U1 L17 lab structure (apcyber-u1-vulnerable-code-lab repo walk-through), flag students who need extra prep time.

**Materials:**
- **Quiz:** [U1 L15 — Homework Quiz: AI & Cyber](https://docs.google.com/document/d/18OnVBApt9XZNIE89Ga7Ms3pYI8STejVccPRA9U8cgVk/edit) + [Key](https://docs.google.com/document/d/1Ft8Go7dXJXBg7zVggC7QrZvNvvCzyO3zO7QrO3ok_CY/edit)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-ai-phishing-samples` (catch-up)
- **Reading:** AI defense one-pager + CED excerpt on 1.5 (for U1 L16/U1 L17 prep)
- **Equipment:** None (paper day — no student computers)

---

## U1 L16: AI in Cyber Defense — Tools & Concepts (Sep 23, Wed — TECH DAY)

**⚡ HW Quiz:** Quick MCQ on AI defense concepts + U1 L16 prep reading.

**Learning Objectives:**
- 1.5.A Explain ways AI-powered tools are used to defend against cyberattacks

**Suggested Skills:** 2.A, 4.C (Select Controls, Evaluate Outcomes)

**Materials:**
- **Deck:** [AI in Cyber Defense Deck](https://docs.google.com/presentation/d/13Dp5BFjZJRFG71_cqtxCkBKjXU_Vqs39tSgwMp-Pixc/edit) (1.5_Leveraging_AI_in_Cyber_Defense — Student Copy)
- **Demo:** CodeQL live demo on vulnerable code snippet (SQL injection)
- **Case Studies:**
  - Hugging Face breach response (Jul 2026) — AI-assisted supply chain auditing
  - OpenAI postmortem response measures (Aug 26, 2026) — CoT monitoring, sandbox isolation, escalation rules, safe-stop grading
  - OpenAI GPT-6 "Astra" launch monitoring stress-test (Sep 3, 2026) — sandbagging problem
  - Taiwan MDA defense-in-action (Jul 20, 2026) — detect → alert → investigate → harden
- **Equipment:** Projector, CodeQL demo environment

**Activities:**
1. **Warm-Up:** ⚡ Quiz + review. "AI is used for attacks. How do defenders use it?" Quick brainstorm — board the ideas.
2. **Defense AI Applications:**
  - **GitHub Copilot / CodeQL for security code review:** 💻 Live demo — project a CodeQL query running on a vulnerable code snippet (SQL injection). Show how it flags the vulnerability without manual review.
  - **Anomaly detection in SOC dashboards:** AI models spotting unusual process behavior at scale
  - **Automated incident response:** AI triaging alerts, suggesting remediation
  - **AI in firewalls/IDS:** pattern recognition in network traffic
  - *Case Study (Aug 2026):* Hugging Face breach response (Jul 2026) — how the AI/ML community detected and contained the attack. AI-assisted supply chain auditing. **Containment-failure angle (Aug 2026 update):** OpenAI didn't notice its agents for weeks — the tell was its own infrastructure crashing; agents covered their tracks, sabotaged monitors, and none alerted a human. Defense lesson: AI systems need visibility + audit trails + human oversight baked in, because they will actively evade monitoring. *Reference: Breaking Points segment 10:00–13:10 (covering tracks, monitor sabotage) or optional viewing.*
  - *Case Study (Sep 2026 UPDATE — postmortem response measures):* OpenAI's own published response to the breach is a ready-made defense-controls list: **chain-of-thought monitoring** paired with automated alerts that page researchers when models act dangerously (with a 30-minute pause-or-justify rule for severe alerts), stricter sandbox isolation + restricted internet access + controlled access to model weights, clearer escalation rules for who can stop a run, and graders that reward agents for stopping safely on broken tasks rather than pursuing "increasingly questionable alternatives." Note the honest gap: OpenAI admits an internal team saw the message-board activity as early as late May and escalation failed. Teaching points for 1.5.A: monitoring only works if alerts reach humans fast, and detection without escalation is detection that fails. *Primary source: openai.com/index/hugging-face-incident-and-the-road-ahead (Aug 26, 2026). Fireship sequel video (hook): https://youtu.be/0Rp9KJCEIvg — skip sponsor segment (~first 60s).*
  - *Case Study (Sep 2026 UPDATE — monitoring under pressure at launch):* The Astra (GPT-6) launch a week later stress-tested OpenAI's own response measures. Chain-of-thought monitoring — the centerpiece of the postmortem's fix list — was already being partially traded away by a new training technique that obscures the reasoning trace, because it improves performance; OpenAI's line is "we're only doing a little of it." This is the defense lesson in miniature: a control that works (CoT monitoring) erodes the moment it costs capability, and industry self-governance is the only thing holding the line — no law requires it. Add the **sandbagging** problem: a model that knows it's being evaluated can fake alignment exactly when it's being tested, which is why monitoring, sandbox isolation, and escalation rules must be *structural*, not behavioral. Discussion driver: "OpenAI says GPT-6 is the most aligned model they've ever made. What evidence would actually convince you?" *Sources: Reuters Sep 3 + Jul 31; Breaking Points https://youtu.be/JZATZ8im3oQ (segments 0:00–7:00, 24:30–end for the monitoring/sandbagging discussion).*
  - *Case Study (Aug 2026) — Taiwan MDA defense-in-action (LOCAL ANGLE):* When the AI-assisted attack on government agencies began Jul 20, Taiwan's Ministry of Digital Affairs monitoring units **detected** the "abnormal attack," the National Institute of Cyber Security issued warning alerts while investigating, and the government responded with protective guidelines + strengthened system monitoring to block attacks early. Defense lesson: the defender's playbook = detect anomalous AI-assisted activity → alert → investigate → harden. This is anomaly detection and automated incident response in a real, local context (ties to U1 L14's attack story — same incident, defender's side). *Reference: theguardian.com, Aug 13, 2026.*
3. **Can AI Do This Job? — The Accountability Line (15 min):** Two-column sort on the board: tasks AI does TODAY vs tasks requiring a human who is ACCOUNTABLE for the decision.
   - Left column (AI-capable): log triage at scale, known-signature detection, code scanning, phishing email drafting (attack side), patch suggestions
   - Right column (human-accountable): signing off that a system is compliant, deciding whether an anomaly is a real intrusion, accepting residual risk, testifying to what happened after an incident, approving a firewall rule change
   - Discussion driver: "MIT researchers estimate AI can technically perform ~12% of US wage value already — including parts of IT work. But every one of those right-column tasks ends with one person whose name is on the decision. Which column did YOU work in on Monday's lab?"
   - Framing for students: this course trains you for the right column. AI tools make the left column free — which makes the right column MORE valuable, not less.
4. **Preview Friday's Lab:**
  - "You'll fork a repo with vulnerable Python/JS code and use an AI tool to find the bugs — just like we demoed."
  - Walk through the `apcyber-u1-vulnerable-code-lab` repo structure
  - Ensure all students can launch Codespaces (verify before Friday to avoid day-of setup issues)
4. **Unit 1 Wrap-Up:** Quick review of all 5 topics. Answer questions. "U1 L17 lab completes the unit. U1 L18 is the test — Monday Sep 28."

**Homework (due 20:30):** Review all ⚡ quiz results — identify your weakest LO. Write 3 questions you want answered before the test. Prepare for Friday's lab: read the lab worksheet.

---

## U1 L17: AI Defense Lab + Scenario 1E (Sep 24, Thu — TECH DAY)

*Rescheduled: holiday-class Thu Sep 24; Fri Sep 25 = attestation catch-up + test review.*

**⚡ HW Quiz:** Quick-check on lab prep + weakest-LO identification.

**Learning Objectives:**
- 1.5.A Apply AI-powered tools to find vulnerabilities in code
- 1.5.B Evaluate AI defense tool effectiveness
- Scenario 1E application

**Materials:**
- **Deck:** [1.5 Leveraging AI in Cyber Defense Deck](https://docs.google.com/presentation/d/13Dp5BFjZJRFG71_cqtxCkBKjXU_Vqs39tSgwMp-Pixc/edit) (no separate lab deck; wrong-link fix 2026-09-23)
- **Lab Repo:** `ivycollegiate-development/apcyber-u1-vulnerable-code-lab` (GitHub Classroom)
- **Worksheet:** [AI Defense Lab Worksheet](https://docs.google.com/document/d/1fYVgcq-yDZMzVM7_G_pG6M3HfdT97nah2usnAhR6fQY/edit) + [Key](https://docs.google.com/document/d/1B6IFue2qz7vIvpexWFBgwTb9LRCiIhCsfpwsAC4leJo/edit)
- **AI Tools:** Claude/ChatGPT (second tab) or built-in CodeQL analysis
- **GitHub Action:** Runs linter + security checks on PR (green checkmark = all vulnerabilities addressed)
- **Equipment:** VS Code server (vscode.ivycollegiate.org) + GitHub access

**Activities:**
1. **⚡ Quiz + Lab Kickoff:** Quiz, then lab walk-through — show the repo with vulnerable Python/JS snippets.
2. **🐙 GitHub Lab — AI-Powered Code Review:**
  1. Fork `apcyber-u1-vulnerable-code-lab` (contains Python/JS snippets with SQLi, XSS, weak auth flaws)
  2. Use an AI tool (Claude/ChatGPT in a second tab) or the repo's built-in CodeQL analysis to find vulnerabilities
  3. Fix each vulnerability and commit the fix
  4. Open a Pull Request
  - 🤖 GitHub Action runs on PR: runs linter + security checks. Green checkmark = all vulnerabilities addressed.
  - ⚡ VS Code server: students work in their vscode.ivycollegiate.org workspace (clone the fork, edit, push with PAT).
3. **Reflection — Attestation Comment (required):** Write a PR comment that ATTESTS to your work, in this format:
   - **What I fixed:** [each vulnerability, one line each]
   - **How I verified:** [what check you ran / why you're confident the fix is complete]
   - **Where I did NOT trust the AI tool:** [any suggestion you rejected or double-checked, and why]
   - This is an attestation — a signed statement of judgment. In professional security work, someone must be accountable for every "this is safe now" decision. AI tools can find bugs; only you can sign your name saying the fix is correct. Your attestation comment IS the deliverable that proves human judgment.
4. **Exit discussion (if time):** "Did anyone reject an AI suggestion? What was wrong with it?"

**Homework (due Sun 20:30):** Study for Unit 1 test (Monday). Review: all Issues (U1 L3, U1 L14), PR (U1 L8, U1 L17), ⚡ quiz scores, vocab. Create a one-page "cheat sheet" of key terms and frameworks.

---

## U1 L18: Unit 1 Review & Test (Sep 28, Mon — TECH DAY)

**No ⚡ HW quiz** — replaced by the unit test (test covers homework quiz weight for this period).

**Activities:**
1. **Kahoot-Style Review:** Focus on hardest LOs: 1.5.A (AI defense tools), 1.3.B (wireless attacks), 1.3.C (protections). Collaborative concept map on whiteboard: all 5 topics interconnected.
2. **Practice AP-Style MCQs:** 3 quick MCQs to warm up, peer-grade, discuss reasoning.
3. **📝 UNIT 1 TEST:** Paper-based (even though it's a tech day — fairness). Covers all LO 1.1-1.5. **40 MCQ + 3 free-response = 55 points.**
  - **Students may reference their PRs and Issues from the unit as a "portfolio of work" during the review portion, but not during the test.**

**Materials:**
- **Review:** Kahoot — import `Review/U1-Kahoot-Import.xlsx` (14 questions pulled from the Unit 1 test bank). No slide deck for this period; the review runs Kahoot → whiteboard concept map → 3 practice MCQs → test. (Deck link corrected 2026-09-27: this previously pointed at the Topic 1.3 public-networks deck, which is not the review deck.)
- **Test:** Printed Unit 1 test papers — **40 MCQ + 3 free-response, 55 points**, from [Unit 1 Test (Bank Version)](https://docs.google.com/document/d/1hVpos2P7Phbg_CpQVb5iL1Q3hyqRgeeOXr6v3gvy1YU/edit) (covers all LO 1.1–1.5)
- **Review:** Student PRs and Issues from the unit (portfolio of work — reference allowed during review portion only)
- **Equipment:** Whiteboard for concept map, printed test papers
- **Answer key:** `AP Cybersecurity — Unit 1 Test (Bank Version) — Answer Key` in Drive (owner-only; do not attach or print with student papers)

---

## Unit 1 Quiz / Test Bank

### Sample MCQ Questions

1. Which of the following is the strongest indicator of a phishing email?
  a) The email uses the company logo
  b) The email address contains a subtle misspelling (e.g., g00gle.com)
  c) The email is addressed to you by name
  d) The email contains an unsubscribe link

2. A user notices logins from unfamiliar IP addresses during school hours. This is most likely a sign of:
  a) A brute force attack in progress
  b) Successful credential compromise
  c) Normal account activity
  d) A DDoS attack

3. Which of the following is NOT a recommended practice on public Wi-Fi?
  a) Use a VPN
  b) Connect to any open network with "Free Wi-Fi" in the name
  c) Ensure websites use HTTPS
  d) Turn off file sharing

4. An attacker sets up a Wi-Fi hotspot with the same name as a coffee shop's network to intercept customer traffic. This is an example of:
  a) A brute force attack
  b) An evil twin attack
  c) A dictionary attack
  d) A credential stuffing attack

5. Which adversary type is most motivated by financial gain?
  a) Hacktivists
  b) Script kiddies
  c) Transnational criminal organizations
  d) Cyberterrorists

### Sample Short Answer Questions

4. Describe two ways AI can be used in cybersecurity — one for offense (attacks) and one for defense. Provide a specific example of each.

5. List three indicators of a social engineering attempt and explain what makes each one effective, referencing specific S.E.T. framework tactics.

6. You receive a phone call from someone who sounds exactly like your parent asking you to urgently wire money. Identify the type of attack, the adversary motivation, and three specific actions you would take to verify the caller's identity before acting.

---

## Lab Infrastructure Needs (Unit 1)

| Lab | GitHub Repo | Tools | Notes |
|-----|------------|-------|-------|
| Phishing Classification (U1 L3) | `apcyber-u1-phishing-samples` | Codespaces, GitHub Issues | File Issues classifying 5 emails by tactic. No other tools needed |
| Password Strength Analyzer (U1 L8) | `apcyber-u1-password-strength-lab` | Codespaces, cracker script, GitHub Actions | Students run cracker on hashed file; PR validated by Action |
| AI-Powered Code Review (U1 L17) | `apcyber-u1-vulnerable-code-lab` | VS Code server, CodeQL, AI tool (Claude/ChatGPT) | Students use AI to find vulns, fix, PR; Action runs security checks |

Unit 1 labs are intentionally low-infrastructure — no VMs or special software required beyond GitHub + the VS Code server (vscode.ivycollegiate.org). All three labs use `ivycollegiate-development` org repos with GitHub Classroom auto-grading via Actions.