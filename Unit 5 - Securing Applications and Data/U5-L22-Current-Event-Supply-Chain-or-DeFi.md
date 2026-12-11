# U5 L22: Current Event — Supply Chain or DeFi Laundering (PAPER DAY)

**⚡ HW Quiz (5 min):** 4 MCQ — detection indicators, WAF modes, DLP limits, what a log baseline is.

**Learning Objectives:**
- CED Topic 5.5 · Skill 2.A — Analyse software trust and provenance as a security problem
- CED Topic 5.5 · Skill 1.D — Distinguish claimed from verified properties of a system
- CED Skill 4.C — Argue a disputed classification to a single agreed answer

**Materials:** Slides; `Worksheets/U5-L22-Current-Event-Binance-Hack.md` (Option B); the supply-chain case pack (Option A); risk-register template; vocabulary bank for Topics 5.5 and 5.6.

*Timing assumes one option only: 5 + 5 + 25 + 10 + 5 = 50 minutes. Both option blocks are shown for planning; students take one.*

**Class-size note:** this class has **three students**. Run the register as a single group with explicit ownership — each student owns at least two lines, no line is decided by one person alone, and disputed items resolve to one agreed answer.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Choose, then commit (5 min):** Option A (supply chain) or Option B (DeFi laundering). Students pick one, and the gallery walk covers whichever they did not. Choosing early prevents the drift that kills this period.

3. **Option A — supply-chain analysis (25 min):** The SolarWinds template first: compromise of software you trust, delivered through the normal update path. Then the inverted case — software with no audit and no provenance, distributed to people who assume it is safe. Build a risk register covering at least: unsigned binaries and what integrity verification would require, no vulnerability-disclosure or release process, AI-generated code with no human review, licence and patent exposure, and vendor lock-in if the project matures. Every claim in the pack is tagged **[claimed]** or **[verified]** — keep the tags.

4. **Option B — DeFi laundering (25 min):** The worksheet's transaction analysis: a DevOps compromise, a stablecoin freeze, a mixer, a loan position, and the freezable/unfreezable classification. Option B's core question is authority, not cryptography — who can reverse a transfer, and on whose order.

5. **Gallery walk (10 min):** Two minutes per side, one presenter each, one question from the other side. The question that should surface on both: *what would you have needed to know beforehand?*

6. **Exit ticket (5 min):** Three terms from the 5.5/5.6 bank, one sentence each.

**Homework (due 11:59 PM — 3 MCQ at the start of U5 L24):** Nothing new. Bring the risk register or the transaction analysis to the sprint as revision material.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. The chosen case artefact marked for evidence and tagging discipline.
- **Re-verify before teaching.** The Option A case figures were captured well before this period; the frame of the lesson is that the story is still moving. Check current status first, and if the project has died or been absorbed, run the same framework on the current best case.
- **Never assert contested claims.** "[claimed]" and "[verified]" are the lesson; collapsing them is what the period exists to prevent.
