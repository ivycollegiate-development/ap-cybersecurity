# U4 L10: FRQ Walk-Through — Stolen Laptop Scenario (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ on 4.3 — hardening baseline, patch latency versus patch debt, what full-disk encryption does not protect.

**Learning Objectives:**
- 4.1.A–4.1.C Apply device vulnerability and attack surface reasoning to a specific loss scenario
- 4.2.A–4.2.C Explain which authentication failure the scenario exposes and what would have contained it
- 4.3.A–4.3.D Justify the missing controls, naming the CED topic for each

*Three-part FRQ, 4.1 / 4.2 / 4.3, peer-scored. This is the unit's formative run at the free-response format before the test.*

**Materials:** `Worksheets/U4-L10-FRQ-Stolen-Laptop.md` (printed, one per student), `References/U4-FRQ-Rubric.md` (printed, one per student), coloured pens for peer marking. **No computers.** 25 minutes of writing, strictly timed.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Frame the scenario (3 min):** Read the setup aloud once — the engineer, the taxi, the unpassphrased SSH key, the VPN config, the unencrypted recipe PDFs, the live SSO cookies, BitLocker with TPM only, standard user, MDM enrolled but no remote wipe. Do not analyse it yet. The point of reading it aloud is that students hear the four things they will otherwise skip.

3. **Teach the move, not the answer (7 min):** Put the three parts on the board and next to each, the sentence stem that earns marks:
   - (a) "The control that was missing or misconfigured was ___ (CED 4.x), which increased impact because ___."
   - (b) "The authentication failure was ___; it could have been contained by ___, which would have limited the exposure to ___."
   - (c) "Ranked by blast radius: ___, because ___; the cheapest control that changes the ranking is ___."
   Then the rule that decides most scores: **a control with no CED topic named is half a mark**, and a risk with no mechanism is the other half.

4. **Timed write (25 min):** Silent. Circulate but do not coach. Note which students write a list of products instead of controls — that is the pattern to debrief.

5. **Peer score against the rubric (8 min):** Swap papers, mark in a different colour, rubric only, no comments in prose. Collect the papers with both sets of marks visible — your grade is the rubric score, the peer mark is the evidence of whether the class can apply the rubric.

6. **Debrief (2 min):** Three questions, hands only: who named a CED topic for all three parts; who ranked by blast radius rather than by severity; who wrote "encrypt the laptop" as the fix for a laptop that was already encrypted. The last one is the most common failure on this scenario and it is worth naming out loud.

**Homework (due 11:59 PM — completed worksheet at the start of U4 L11):** Finish any unanswered part. Bring the marked paper to U4 L11; the workshop starts with a five-minute review of the three lowest-scoring rows across the class.

---

## Assessment Notes

- **Graded:** FRQ, 25 pts, rubric-scored, counted as formative with the peer mark recorded separately.
- **What the rubric rewards:** CED topic named per control, mechanism per risk, and a ranking with a stated basis. Length is not a criterion.
- **Common errors:** "encrypt the laptop" (already encrypted — the failure is TPM-only with no PIN); "use a stronger password" for an unpassphrased key; naming a product instead of a control class; treating remote wipe as a control that prevents exposure rather than one that limits it.
- **Pacing:** the timed write is fixed. If the period runs short, cut the debrief to one question, never the peer scoring — the peer scoring is what tells you whether the rubric is understood.
