# U5 L25: LAB — Secure Code Review (GITHUB LAB)

**⚡ No HW quiz.** Lab day.

**Learning Objectives:**
- CED Topic 5.5 · Skill 2.D — Review code for the five vulnerability classes and rewrite the defects
- CED Topic 5.5 · Skill 2.B — Name the layer that should have caught each defect
- CED Skill 4.D — Document a review as findings, evidence, and fix — the shape a real review takes

**Materials:** VPS + code-server, cloned `apcyber-u5-secure-code-review-lab`, the U5 L13 snippet rewrites as reference, findings template in the repo.

---

## Activities

1. **Setup (5 min):** Repo cloned. The findings format on the board: location, class, evidence, fix, layer. Five fields, no prose paragraphs.

2. **Review pass (20 min):** Work the repository file by file looking for SQLi, XSS, command injection, path traversal, and insecure deserialisation. Expect students to find the obvious three and miss the two that need two files read together — that gap is the lesson.

3. **Fix pass (12 min):** For each finding, rewrite the offending code. Parameterised queries, output encoding, argument arrays instead of shell strings, allowlisted path joins, and a safe deserialisation boundary. The rewrite must be minimal — a rewrite that changes behaviour is a regression risk, and say so.

4. **Layer attribution (8 min):** For every finding, name the control that should have caught it and at what stage — review, SAST, DAST, or runtime. A finding with no layer is a complaint.

5. **Exit ticket (5 min):** "The class you found least often, and the trick that would have found it."

**Homework (due 11:59 PM — lab repo committed before the Unit 5 test):** Commit findings and fixes. This lab is the closest thing in the unit to the FRQ's part (d).

---

## Assessment Notes

- **Graded:** repo — all five classes found, fixes minimal and correct, layer attributed.
- **Missing one class is the normal outcome.** Mark the four found well above the five found carelessly; the rubric rewards evidence over coverage.
- **The lab is a review, not an attack.** No exploiting the running app in this period; keep the distinction explicit — reviewers read, testers probe.
