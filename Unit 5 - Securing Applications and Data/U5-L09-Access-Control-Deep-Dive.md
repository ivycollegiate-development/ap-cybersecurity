# U5 L09: Access Control Deep Dive — DAC, MAC, RBAC, ABAC (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — what Diffie-Hellman produces, RSA versus ECC at equal strength, why the private key never leaves the device.

**Learning Objectives:**
- CED Topic 5.2 · Skill 2.B — Select the correct access control model for a scenario and defend the choice
- CED Topic 5.2 · Skill 2.D — Configure a role matrix and detect privilege creep
- CED Topic 5.2 · Skill 1.C — Explain least privilege and separation of duties operationally

**Materials:** Four scenario cards (one per model), blank RBAC matrix for ICA's grade system, privilege-creep audit sheet, exit-ticket slips.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Retrieval, not reteach (7 min):** Four models on the board, definitions from memory, thirty seconds each. Fill gaps only where the class is silent — this is a paper day, not a second lecture.

3. **Four-scenario exercise (18 min):** One card per pair. Each names a system and an unusual requirement: a hospital where records access must follow the patient's care team; a defence contractor with classified material and a need-to-know rule; a franchise where each store manager administers their own staff; a lab where analysts work only from approved devices during approved hours. Students name the model, justify it in two sentences, then name the model that would *fail* and why. Rotation after nine minutes.

4. **RBAC for ICA (13 min):** Build the matrix for the grade system: five roles, six permissions, then place eight named users. The audit step is the real work — find one place where a role has a permission it does not need and remove it, documenting what breaks.

5. **Exit ticket (7 min):** "The model you would not choose for a school, and the reason."

**Homework (due 11:59 PM — 3 MCQ at the start of U5 L10):** Finish the matrix. Note the single permission you removed and the consequence.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Scenario cards and matrix marked for justification quality, not for a single right answer.
- **Every scenario has a defensible second answer.** Mark the reasoning, and mark whether the student named a failing model — that is the discriminating skill.
- **Privilege creep is the transferable finding.** Students who can spot an over-permissioned role in a made-up matrix can spot one in the access control lab next period.
