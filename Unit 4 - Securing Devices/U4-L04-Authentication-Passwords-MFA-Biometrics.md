# U4 L4: 4.2 Authentication — Passwords, MFA, Biometrics (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ held over from U4 L2 — attack surface versus vulnerability, CVE versus CVSS, patch management. Plus one on the three authentication factors from the pre-lab.

**Learning Objectives:**
- 4.2.A Explain authentication factors and multi-factor authentication, and why two instances of one factor is not MFA
- 4.2.B Analyze password-based authentication vulnerabilities — unsalted hashes, weak work factors, credential stuffing, spraying, timing leaks
- 4.2.D Analyze multi-factor authentication bypass techniques — push fatigue, OTP phishing, SIM swap, replay

**Materials:** Slides, guided notes handout, `References/U4-Vocabulary-Reference.md` (authentication rows), whiteboard. Password-strength demonstration prepared in advance (offline, pre-computed — no live hashing site).

---

## Activities

1. **Quiz (5 min):** Hand out, collect, do not review yet. Review happens in the hook, where the wrong answers are the teaching material.

2. **Hook (4 min):** "Eleven of you have the same password on two accounts. Two of you have it on five." Do not ask for a show of hands — ask what a single breached shopping site hands an attacker. Land: **the password is not the secret, the reuse is the vulnerability.**

3. **Direct instruction — how passwords are stored (10 min):**
   - Hashing is one-way; a hash is not encryption and cannot be reversed.
   - **Salt** — per-user random value mixed in before hashing, so the same password produces different hashes and a precomputed table is useless.
   - **Pepper** — an application-wide secret added on top; protects a stolen database only until the application server is also stolen.
   - **Work factor** — bcrypt, scrypt, argon2 deliberately slow. A fast hash is a design flaw even when it is salted.
   - Unsalted SHA-256, as in L3's first endpoint, is the historical default and the reason breach dumps are crackable in hours.

4. **Direct instruction — attack classes (8 min):** Credential stuffing (reuse across sites), password spraying (one common password across many accounts, stays under lockout thresholds), rainbow tables (defeated by salt), timing and enumeration (defeated by constant-time comparison and uniform error messages). For each, the control: reuse detection and MFA for stuffing, lockout plus monitoring for spraying, salt plus slow hash for offline cracking.

5. **Direct instruction — MFA and its bypasses (10 min):** Categories again, then the bypasses students will see on the test:
   - **Push fatigue** — repeated approval prompts until the user taps accept.
   - **OTP phishing / real-time relay** — the code is correct, it is just being typed into the attacker's page.
   - **SIM swap** — SMS as a factor is only as strong as a carrier's customer service.
   - **Replay** — a wide verification window or a lost replay cache, which is exactly L3's third endpoint.
   - **Biometrics** — false accept versus false reject rate, liveness detection, and the fact that a fingerprint cannot be reissued. Strong as a factor, weak as a sole credential.

6. **Activity — weakest login competition (8 min):** Three login designs on the board: password only; password plus SMS code; passkey with device biometric. Groups argue which is weakest and name the attack that breaks it. The expected landing is not the ranking — it is that **the second design's weakness is the recovery path, not the code.**

7. **Exit ticket (5 min):** "Your school account is protected by password plus an authenticator app. Name one attack that still works and the control that closes it." Collect.

**Homework (due 11:59 PM — vocabulary drill runs at the start of U4 L5):** Read CED 4.2.C and 4.2.D. Learn the 4.1–4.2 terms on the vocabulary reference; the drill is 20 matched items and the concept map is graded on connections, not definitions.

---

## Assessment Notes

- **Graded:** the 4-MCQ quiz, 10 pts. Exit ticket scored for naming a real bypass, not for naming a general category.
- **Students will ask whether SMS counts as MFA.** It does — and it is the weakest possession factor in routine use. Both halves of that answer are required.
- **Common error:** describing a salt as "encryption" or as something the user types. It is neither.
- **Pacing:** the biometric block is the one that gets skipped. Do not skip the irrevocability point — it is the source of the FRQ answer on L10.
