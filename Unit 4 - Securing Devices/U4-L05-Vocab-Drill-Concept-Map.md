# U4 L5: Vocabulary Drill + Concept Map — 4.1–4.2 Terms (PAPER DAY)

**No separate HW quiz.** The drill is the retrieval practice this period, and it is graded.

**Learning Objectives:**
- 4.1.A Explain device vulnerabilities, including the malware classes that target a personally owned device and the control that blocks each
- 4.1.B Analyze attack surfaces using the vocabulary precisely (surface, vector, entry point, reduction)
- 4.2.A–4.2.C Explain authentication factors and the vulnerability class attached to each

*The malware classes were taught in U4 L1. This period only reactivates them — five minutes of recall, not a fresh build. If the class cannot reproduce the seven classes without notes, the gap is L1, not this lesson.*

**Materials:** `Worksheets/U4-L05-Vocab-Drill-Concept-Map.md` (printed, one per student), notecard decks (one per pair, 12 cards), whiteboard and markers, `References/U4-Vocabulary-Reference.md` (class set). **No computers.**

---

## Activities

1. **Notecard speed drill (12 min):** Pairs drill 12 terms — 60 seconds per card, one partner defines, the other corrects against the reference. Terms: attack surface, attack vector, vulnerability, exploit, CVE, CVSS, zero-day, MFA, salt, JWT, TOTP, least privilege. Walk the room and listen for two specific errors: **"exploit" used as a synonym for "vulnerability"**, and **"CVE" described as a severity score.** Correct both out loud to the class, not just to the pair.

2. **Worksheet, Part 1 — 20-item matching (15 min):** Individual, closed-notes. Collect at the end of the period; it is the unit's vocabulary grade.

3. **Worksheet, Part 2 — concept map extension (8 min):** The printed map already links the three factors to their characteristic failure. Students add three labelled connections of their own. Accept any connection that is defensible and specific; reject "passwords → weak" as a connection, since it names no mechanism.

4. **Whiteboard recall — malware taxonomy (6 min):** One board, students write from memory, class corrects. Seven classes with the **delivery mechanism and the blocking control** beside each — the control is what 4.1.D asks for:
   - **Virus** — needs the user to run it; signature AV plus judgement.
   - **Worm** — spreads itself; patching and segmentation. Stuxnet's class.
   - **Trojan** — arrives as something wanted; signing and store review, defeated by outside installs.
   - **Ransomware** — offline backups and patching.
   - **Spyware** — permission review and EDR.
   - **Rootkit** — secure boot, integrity monitoring, reimage.
   - **Adware** — same delivery path as the rest.

   **"Which are plausible on the phone, and which on the school laptop?"** Different lists — saying why is the assessment.

5. **Exit ticket (8 min):** Two-part, on paper: (a) pick one malware class and name the control that blocks it on a device you own; (b) write one sentence connecting a 4.1 term to a 4.2 term. Collect — this is the 4.1.D evidence the worksheet does not carry.

**Homework (due 11:59 PM — bring the printed pre-lab sheet to U4 L6):** No new reading. Re-read your Part 1 errors and the taxonomy board. The U4 L6 lab opens with the three endpoints from L3 and assumes the vocabulary is fluent.

---

## Assessment Notes

- **Graded:** worksheet, 35 pts total (20 drill, 5 CED mapping, 5 definitions, 5 concept map). Exit ticket recorded as 4.2 evidence toward the unit test.
- **Worksheet gap, flagged not fixed:** Part 3 maps 4.1.A, 4.1.B and 4.2.A–C, but nothing on the sheet assesses the malware classes (4.1.D). U4 L1 carries that evidence; if it should also sit on paper here, the fix is a Part 5 taxonomy table — a change to the worksheet, not to this plan.
- **Common errors:** matching "attack surface" to a vulnerability count; defining idempotency as "runs once"; writing a MITRE ID without the `T` prefix and sub-technique dot.
- **Pacing:** the drill is fixed at 12 minutes and the matching at 15. If the period runs short, take time from the concept map, never from the whiteboard recall — a class that cannot name the seven classes has an L1 problem the test will surface.
