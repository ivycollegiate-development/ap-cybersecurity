# U5 L04: Pre-Lab — Juice Shop Lab Prep (PAPER DAY)

**⚡ No HW quiz.** The pre-lab is the assessment of readiness; the lab itself is next period and cannot start without it.

**Learning Objectives:**
- CED Topic 5.1 · Skill 1.B — Predict which vulnerability classes a given application exposes
- CED Topic 5.1 · Skill 3.D — Plan a contained test: scope, permission, recording
- CED Skill 4.D — State the legal and ethical boundary of testing a deliberately vulnerable app

**Materials:** OWASP Top 10 one-pager, Juice Shop challenge-list printout (categories only, no solutions), prediction sheet, the scope-and-ethics agreement (signed and kept).

---

## Activities

1. **Framing (6 min):** Read the boundary aloud and have every student sign it: the target is the hosted lab instance only; nothing outside it is in scope; no attacks on the school network, other students, or any external site; screenshots go in the lab repo. This is not a formality — it is the same scope statement a penetration test opens with.

2. **Vulnerability mapping (14 min):** Students match Juice Shop's challenge categories against the Top 10 and against the three families from U5 L01. Output: a ranked list — the six categories they expect to find easiest, and why.

3. **Prediction sheet (14 min):** For each of five planned challenges, write what the input probably looks like, what the response would reveal, and what a fix would be. Predictions are graded on reasoning, not accuracy; wrong predictions are revisited at U5 L07.

4. **Setup check (10 min):** Every student clones the lab repo through the GitHub `<> Code` button (HTTPS) into the VPS, opens it in code-server, and confirms the README renders. Anyone who cannot get in is fixed now, not next period.

5. **Exit ticket (6 min):** "The one challenge you expect to fail at, and the reason."

**Homework (due 11:59 PM — lab ready at the start of U5 L05):** Repo cloned and verified. Read the challenge list once; do not attempt any challenge outside the hosted instance.

---

## Assessment Notes

- **Graded:** Prediction sheet and scope agreement, completion only. The lab is graded next period.
- **The signed scope agreement is the record.** If a student later goes off-target, the conversation starts from a document they signed, not an assumption.
- **Fix the cloning problem in this period.** A lab day lost to authentication is the most avoidable failure in the unit; the VPS and code-server path is proven by now.
