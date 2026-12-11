# U5 L13: Protecting Applications — Secure SDLC, Code Review, SAST/DAST (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — what signing proves, what a certificate chain's intermediate does, what a crib is.

**Learning Objectives:**
- CED Topic 5.5 · Skill 2.A — Describe secure-by-design and security-by-default as SDLC properties
- CED Topic 5.5 · Skill 2.B — Place SAST, DAST, and code review at the correct stage of the lifecycle
- CED Topic 5.5 · Skill 1.C — Explain why fixing a defect in design costs less than fixing it in production

**Materials:** Slides; five deliberately vulnerable snippets (printed); the SDLC stage cards; the secure-coding checklist handout.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook (5 min):** "One line — string concatenation in a query — and the cost was measured in millions. When, exactly, should that line have been stopped?" Then the ladder: design, code review, SAST, DAST, WAF. Each step catches a smaller and more expensive subset.

3. **Direct instruction (14 min):** Secure-by-design (threat model before the schema) and security-by-default (the safe option is the unconfigured one). Input validation — allowlist over denylist, with the reason; output encoding as the XSS defence that is *not* input validation; parameterised queries; error handling that does not leak stack traces. SAST reads code without running it, DAST attacks a running instance, and neither replaces review by a person who understands the data flow.

4. **Activity — five snippets (14 min):** Identify the vulnerability class in each — SQLi, XSS, command injection, path traversal, insecure deserialisation — then rewrite the offending line and name the layer that should have caught it. Two are easy, two are moderate, one requires reading two lines together.

5. **Stage-mapping (7 min):** Sort the five controls onto a lifecycle line: requirements, design, implementation, test, deploy, operate. The sorting is the assessment — students who place a WAF in design have not understood what it costs.

6. **Exit ticket (5 min):** "Why input validation alone does not stop XSS — one sentence with the word *encoding* in it."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L14):** Finish the snippets. Write the rewrite for the one you found hardest and explain the layer.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Snippet rewrites marked for the fix, not just the label.
- **The cost argument is what the FRQs reward.** "Cheaper earlier" without a mechanism is a slogan; students need to say *what* gets cheaper — the number of affected users and the breadth of the change.
- **Preposition for U5 L25.** The secure code review lab is where these five classes get exercised on a real repository; flag it.
