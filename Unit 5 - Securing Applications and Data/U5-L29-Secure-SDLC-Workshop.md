# U5 L29: Secure SDLC Workshop — Design Review Simulation (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — attack tree labelling, cheapest-effective-control reasoning, the most-missed test item.

**Learning Objectives:**
- CED Topic 5.5 · Skill 2.A — Derive security requirements from a feature specification
- CED Topic 5.5 · Skill 2.B — Run a design review: threat, requirement, control, verification
- CED Skill 4.B — Give and receive review feedback that names a specific gap

**Materials:** One-page feature spec (a school "lost and found" web app with photo upload, search, and a staff admin area), security requirements template, review sheet, the concept map from U5 L14.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Read the spec (7 min):** Read once, silently. Then the question that opens every design review: what does this feature let a user *do that they should not be able to do*?

3. **Security requirements (13 min):** Derive requirements, not controls. "Uploaded images must not be able to execute in a browser context" is a requirement; "sanitise filenames" is a control. Students write at least six requirements covering input, authorisation, data handling, and logging.

4. **Design review (15 min):** Pairs. One presents requirements, the other attacks them: what is missing, what is unfalsifiable, what cannot be verified. Feedback must name the gap, not the quality — "requirement 3 has no verification method" beats "good work".

5. **Verification pass (6 min):** For each requirement, name how you would prove it was met — a test, a review, a configuration check. A requirement nobody can verify is a wish.

6. **Exit ticket (4 min):** "The requirement you would drop first under time pressure, and what that tells you about the process."

**Homework (due 11:59 PM — 3 MCQ at the start of U5 L30):** Finish the requirement set and the verification column.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Requirement set and review feedback marked — requirement-versus-control discipline is the discriminator.
- **The verification column is what makes it a workshop.** Without it this is a brainstorm; with it, students experience the part of design review that catches real defects.
- **This is the last content period of Unit 5.** The next is a flex day, then the capstone block; nothing new lands after today.
