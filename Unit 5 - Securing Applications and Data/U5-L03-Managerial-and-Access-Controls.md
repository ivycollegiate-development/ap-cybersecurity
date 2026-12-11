# U5 L03: Managerial and Access Controls — DAC, MAC, RBAC, ABAC (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — the WannaCry chain: which control was missing, which topic explains the spread, what the kill switch did.

**Learning Objectives:**
- CED Topic 5.2 · Skill 2.A — Compare DAC, MAC, RBAC, and ABAC and describe when each is appropriate
- CED Topic 5.2 · Skill 2.C — Classify data and justify which model protects it
- CED Topic 5.2 · Skill 2.B — Apply least privilege to a real permission set

**Materials:** Slides; data-classification cards (12 types); ICA-style permission matrix on paper; guided-notes handout; the school's public acceptable-use summary, printed.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook (5 min):** Four questions, four hands: should a janitor see student grades? Should a teacher see payroll? Should a substitute see medical notes? Should the principal be able to read anyone's mail? Name the pattern — every answer is a policy decision, and a policy is a managerial control.

3. **Direct instruction — the four models (15 min):** DAC (owner decides, NTFS is the example), MAC (labels the system enforces, SELinux and classified documents), RBAC (permissions attach to roles, Active Directory groups), ABAC (attributes and conditions — department plus time plus device posture). Then the distinction students blur: RBAC answers *who are you*, ABAC answers *under what conditions*. Least privilege and separation of duties land here as the two rules that make any model work.

4. **Activity — classify twelve data types (13 min):** Cards on the desk. Sort into Public / Internal / Confidential / Restricted, and write the one-word justification for each. The arguments are the point: cafeteria menu is trivial, emergency contacts are not, CCTV footage sits in a category most students initially misplace.

5. **Activity — policy gap analysis (8 min):** Hand out the one-paragraph policy. Find what is missing: named owner, enforcement mechanism, review cycle, exception process. Five gaps, four minutes, then compare.

6. **Exit ticket (4 min):** "Policy versus procedure — one sentence each, using today's material."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L04):** Complete the permission matrix for the four models on the back of the notes sheet.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Classification cards recorded as participation.
- **ABAC is the one students cannot define.** If they leave without the "conditions, not identity" line, the test item will beat them.
- **Keep the ICA tie-in narrow.** Using the school as the example is good; naming real staff or speculating about their access is not.
