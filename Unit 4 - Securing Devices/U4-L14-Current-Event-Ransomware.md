# U4 L14: Current Event — Ransomware Attack Analysis (PAPER DAY)

**⚡ HW Quiz (5 min):** Opens the period — 3 MCQ on detection methods and coverage gaps from U4 L13.

**Learning Objectives:**
- 4.1.A–4.4.C Apply the whole unit to a real incident: which device surface was reached, which authentication failed, which hardening was absent, which detection missed it
- 4.4.A–4.4.B Explain why the detection stack in the report did not stop the attack earlier

**Materials:** `Worksheets/U4-L14-Current-Event-Ransomware.md` (printed, one per student), the article packet, ATT&CK Enterprise tactic list (printed). **Paper only.**

*Pre-step that is not optional: the article packet must be built before this period. The worksheet is designed around a specific incident and currently names none. Default case if nothing newer is chosen — **Change Healthcare, February 2024** (ALPHV/BlackCat affiliate, US-wide pharmacy outage, ransom paid, roughly 190 million individuals affected). Build the packet from primary reporting, one page, with the outage timeline and the payment decision in it. A 2026 case is better if one is documented well enough to support the ATT&CK map; sourcing it is a decision, not a task to leave to the period.*

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Frame (5 min):** Give the incident in four sentences: who was hit, what stopped working, what was demanded, what was paid. Then set the only question that matters for the analysis: **"Which single control, if it had been in place, would have shortened this by the most days?"** Everything in the period feeds that answer.

3. **Part 1 — attack chain to ATT&CK (15 min):** Individuals, table by table. One technique per tactic, with evidence quoted from the article. Enforce the discipline that makes this worth doing: **no technique without a line of evidence from the text.** Students will try to fill all eleven rows with plausible-sounding technique IDs; a row with no evidence should be left blank and marked as "not reported", which is a real analytic answer and the correct one here.

4. **Part 2 — the Unit 4 lens (12 min):** For each of 4.1 through 4.4, one failed or absent control and one measure that would have helped. This is where the unit's four topics stop being separate chapters: the initial access is a device surface question, the blast radius is an authentication question, the duration is a hardening question, and the discovery delay is a detection question.

5. **Part 3 — the payment debate (8 min):** Two sides, three minutes each, one rebuttal. Hold both to the same constraint: **argue from consequence, not from principle.** The side that says "never pay" must say what happens to patients in the outage window; the side that says "pay" must say what it does to the next hospital's risk.

6. **Exit ticket (5 min):** The step-2 question, answered in one sentence with the control named. Collect — this is the unit's synthesis evidence.

**Homework (due 11:59 PM — study guide started before U4 L15):** Complete the written analysis. Begin the Unit 4 study guide from the vocabulary reference; U4 L15 is a work period and U4 L16 is a timed practice set.

---

## Assessment Notes

- **Graded:** written analysis, 30 pts (10 attack chain, 15 unit lens, 5 position statement). The exit ticket is recorded separately as synthesis evidence.
- **Reward "not reported".** A student who refuses to invent a technique for a tactic the article does not describe has understood the exercise better than one who fills the row.
- **Common errors:** attributing the attack to a tool rather than a technique; treating the ransom payment as the cause of the impact; missing that the outage duration is a recovery question, not an attack question.
- **Pacing:** if the article packet is not ready, this period cannot run as written. The fallback is the U4 L13 coverage-gap activity extended into a full incident walk-through — a weaker period, not a cancelled one.
