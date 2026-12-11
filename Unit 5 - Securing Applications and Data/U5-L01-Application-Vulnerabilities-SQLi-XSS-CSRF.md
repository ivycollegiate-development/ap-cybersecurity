# U5 L01: Application Vulnerabilities — SQL Injection, XSS, CSRF (TECH DAY)

**⚡ HW Quiz (5 min):** 4 MCQ carried in from Unit 4 — input validation, least privilege, what a WAF sees, and the difference between a vulnerability and an exploit.

**Learning Objectives:**
- CED Topic 5.1 · Skill 1.A — Describe how unsanitised input becomes an application vulnerability
- CED Topic 5.1 · Skill 1.B — Explain SQL injection, cross-site scripting, and CSRF, and what each lets an attacker do
- CED Topic 5.1 · Skill 1.C — Identify which control class stops each one

**Materials:** Slides; the three-injection demo page (teacher-hosted, deliberately vulnerable); whiteboard; Unit 5 vocabulary bank; guided-notes handout.

---

## Activities

1. **Quiz (5 min):** Collect the CNY break packet — device hardening checklist plus the unit pre-read — and the quiz together. Mark the packet on completeness; the checklist is the first piece of evidence that students can apply Unit 4 hardening to their own devices.

2. **Hook (4 min):** Write a login form on the board. Ask what happens if the username box receives `' OR 1=1; --`. Take three guesses before showing anything. The point is that the failure is in string concatenation, not in the password.

3. **Direct instruction — SQL injection (14 min):** Unsanitised input reaching a query. Three families: in-band (error-based, UNION), blind (boolean, time-based), out-of-band. Then the fix ladder in order of strength: parameterised queries, then allowlist validation, then a WAF as a net under both. Anchor case: Heartland Payment Systems (2008) — SQLi, 130 million cards, the cost was in the breach response, not the code.

4. **Direct instruction — XSS and CSRF (14 min):** Stored, reflected, DOM-based; why stored is the dangerous one. CSRF: the victim's own session cookie used against them, so authentication is not the defence — anti-CSRF tokens and SameSite are. Keep them separate in students' heads: SQLi attacks the database, XSS attacks other users' browsers, CSRF attacks the user's authority.

5. **Activity — payload identification (8 min):** Five snippets on the guided-notes sheet. Classify each as SQLi / XSS / CSRF / not vulnerable, and name the line that carries it. Review the two hardest aloud.

6. **Exit ticket (5 min):** "Which of the three would a WAF catch most reliably, and which one does a WAF struggle with? One sentence each."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L02):** Finish the guided-notes sheet. Read the OWASP Top 10 list posted in Classroom and mark which three categories the period covered and which it did not.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Notes sheet checked for completion, not accuracy.
- **Do not demo against a live external site.** The demo page is local and deliberately vulnerable; anything else is out of scope and against school policy.
- **The fix ladder is the FRQ answer.** Students who can say "parameterised query first, validation second, WAF third" have the shape of most 5.1 free-response prompts.
