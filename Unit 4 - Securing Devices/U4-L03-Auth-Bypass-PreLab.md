# U4 L3: Pre-Lab — Authentication Bypass Preparation (PAPER DAY)

**No HW quiz.** The 3 MCQ promised at the end of U4 L2 run at the start of U4 L4, because this period is the pre-lab for the U4 L6 lab and the terms need to be in place first.

**Learning Objectives:**
- 4.2.A Explain authentication factors and multi-factor authentication
- 4.2.B Analyze password-based authentication vulnerabilities — unsalted hashing, timing leaks, enumeration
- 4.2.C Analyze token-based authentication vulnerabilities — algorithm confusion in JWT
- 4.2.D Analyze multi-factor authentication bypass — wide verification windows, readable secrets, replay

**Materials:** `Worksheets/U4-L03-Auth-Bypass-PreLab.md` (printed, one per student), printed code snippets for the three endpoints, whiteboard, the lab's `INCIDENT_BRIEF.md` projected or read aloud — **do not hand out the lab repo yet.** No computers: the lab is U4 L6 and students walk in cold by design.

---

## Activities

1. **Hook (5 min):** "A medical device gateway sits between hospital beds and the network that runs them. It has three ways to log in. You have no username and no password, and forty minutes." Ask which of the three they would attack first and why. Record the answers — the class will check them against reality at the end of the period.

2. **Direct instruction — the three factors (10 min):** Something you know (password, PIN), something you have (token, TOTP device, certificate), something you are (biometric). MFA means two or more **different categories** — a password plus a second password is not MFA, and this is the single most common wrong answer in the unit. Name the sub-types students will meet in U4 L6: hash storage, JWT tokens, TOTP.

3. **Worksheet, guided (20 min):** Work the three questions in order, reading each snippet aloud first and letting pairs name the flaw before writing.
   - **Q1, legacy password (4 pts):** unsalted SHA-256 plus a timing leak on the user lookup — one of these lets you crack the stored hash, the other lets you enumerate which usernames exist. Students often conflate them; separate them explicitly. The admin hash in the worksheet is a known plaintext and should be recognised as such, not brute-forced.
   - **Q2, JWT (4 pts):** the verifier accepts two algorithms: `algorithms=["RS256", "HS256"]` with a public key used as the key material. Algorithm confusion means signing with HS256 using the public key as the HMAC secret — a value the server prints at startup, so it is not a secret at all.
   - **Q3, TOTP MFA (4 pts):** a 300-second window and a world-readable secret dict. With the secret you can compute the code offline; with the window you can replay it. Say the sentence out loud: **the second factor was stored next to the first.**

4. **Predict and commit (7 min):** Each student writes, on the back of the worksheet, the order they will attack the three endpoints in U4 L6 and one sentence of justification. Collect nothing — they keep it and compare against what actually happens.

5. **Exit ticket (3 min):** "Which of the three endpoints is worst, and what is the one-line fix?" Collect on paper.

**Homework (due 11:59 PM — 3 MCQ at the start of U4 L4):** Finish any incomplete worksheet questions. Read CED 4.2.B and be ready to explain why a salt defeats a rainbow table but not a weak password.

---

## Assessment Notes

- **Worksheet is worth 12 pts** (3 questions × 4). Grade for the mechanism named, not the exploit written — a student who says "unsalted hash, so a rainbow table works" earns the mark even if they cannot produce the plaintext.
- **Do not pre-teach the exploit.** The U4 L6 lab is the payoff; a period spent walking the code line by line turns it into copying.
- **Common errors:** calling a second password MFA; treating the public key as secret; assuming the TOTP window is a code-quality issue rather than an authentication bypass.
- **Pacing:** if the period runs short, cut step 4 before step 3's Q3 — the MFA endpoint is the one students get wrong on the test.
