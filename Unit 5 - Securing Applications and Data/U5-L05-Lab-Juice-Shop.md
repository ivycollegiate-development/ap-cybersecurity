# U5 L05: LAB — OWASP Juice Shop (GITHUB LAB)

**⚡ No HW quiz.** Lab day. The exit ticket is the record of what was achieved.

**Learning Objectives:**
- CED Topic 5.1 · Skill 1.B — Exploit SQL injection and XSS in a contained application
- CED Topic 5.1 · Skill 3.D — Document findings reproducibly: payload, response, evidence
- CED Topic 5.5 · Skill 2.D — Propose the fix for each vulnerability found

**Materials:** VPS + code-server, cloned lab repo (`apcyber-u5-juice-shop-lab`), hosted Juice Shop instance, screenshot folder in the repo, the challenge tracker from U5 L04.

---

## Activities

1. **Setup and scope reminder (5 min):** Instance URL on the board, repo open, screenshots to `evidence/`. Restate the boundary in one line: the hosted instance is the only target.

2. **Guided challenge — SQL injection (18 min):** Three escalating tasks: bypass the login with a comment-terminated payload; extract a user list through a UNION-style injection; determine a value one character at a time with a boolean oracle. The third is where most students stop — the technique is a loop, not a trick, and the lab rewards patience over cleverness.

3. **Guided challenge — XSS (17 min):** Reflected in the search field, then stored in a product review. The stored one is the lesson: the payload persists, executes for every visitor, and the student's own browser is the victim. Demonstrate the simulated cookie capture once, from the front, rather than letting students improvise it.

4. **Document as you go (5 min):** Every finding needs four fields: challenge, payload, what the response showed, what the fix is. A finding without a payload is a claim, not evidence.

5. **Exit ticket (5 min):** "The harder of the two, and the reason — one sentence, specific to a payload."

**Homework (due 11:59 PM — findings brought to U5 L07):** Complete the evidence folder and commit it. Findings are peer reviewed at U5 L07; an empty folder is an empty review.

---

## Assessment Notes

- **Graded:** lab repo — findings documented, evidence committed, fixes proposed. Rubric: each of the five challenges scores on payload validity, evidence, and fix quality.
- **The scope boundary is graded too.** Any attempt outside the instance fails the lab regardless of findings; say so at the start, not afterwards.
- **Expect two students to solve nothing and one to solve everything.** Pair the second with the first for the last ten minutes; the peer teaching is more effective than teacher rescue at that point.
