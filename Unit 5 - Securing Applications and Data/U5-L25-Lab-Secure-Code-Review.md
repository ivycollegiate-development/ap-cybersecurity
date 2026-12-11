# U5 L25: LAB — Secure Code Review (GITHUB LAB)

**⚡ No HW quiz.** Lab day.

**Learning Objectives:**
- CED Topic 5.5 · Skill 2.D — Find planted vulnerabilities in a legacy service by manual review, then confirm them with static analysis
- CED Topic 5.5 · Skill 2.B — Classify each finding by CWE ID and OWASP Top 10 category
- CED Skill 4.D — Remediate each finding and prove the fix with a regression test

**Materials:** VPS + code-server, cloned `apcyber-u5-code-review-lab`, the U5 L13 snippet rewrites as reference, `findings_template.csv`, `remediation_log.md`.

---

## Activities

1. **Setup and read the target (6 min):** Repo cloned, README open. The target is a legacy **patient scheduling service** in `scheduler/` — `app.py`, `db.py`, `auth.py`, `utils.py`. Eight planted vulnerabilities across injection, authorisation, secrets handling, and deserialisation. This is a code review, not an attack: nobody runs the app against a live target today.

2. **Manual review pass (16 min):** Threat-model first, then read. Ask of each file: what does this accept, where does it go, and who is allowed to send it. Write candidate findings into `findings_template.csv` as you go — location, suspected class, one line of evidence. Expect the obvious injection in the first five minutes and the missing authorisation check to take the rest.

3. **Confirm with Semgrep (8 min):** Run the starter rule set against `scheduler/`. The point is not that the tool finds what the students missed — it is that the tool misses what the students found. Compare the two lists and record the delta in the remediation log; that delta is the argument for review *and* SAST, and it is an exam answer.

4. **Classify (6 min):** Every finding gets a CWE ID and an OWASP Top 10 category. Ungraded classification is a guess; the IDs are what a real review submits.

5. **Remediate (9 min):** Fix at least four findings. Each fix gets a line in `remediation_log.md`: what was wrong, what changed, why that change is minimal. A rewrite that alters behaviour is a regression risk, and it is marked as one.

6. **Regression test and submit (5 min):** Add a test in `tests/test_remediation.py` that fails on the original code and passes on the fix. Then push the branch so the workflow runs.

**Homework (due 11:59 PM — lab repo committed before the Unit 5 test):** Commit findings, fixes, log, and at least two regression tests. This lab is the closest thing in the unit to the FRQ's remediation part.

---

## Assessment Notes

- **Graded:** repo — findings CSV (8 rows minimum), CWE/OWASP classification, remediation log, regression tests, workflow passing.
- **Reward the delta, not the coverage.** A student who finds six by hand and shows what Semgrep missed scores above one who runs the tool and copies its output — the second has learned a command, the first has learned the job.
- **Minimal fixes only.** If a fix rewrites a function, ask what else the function did.
