# U5 L07: Peer Review — Juice Shop Findings (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — symmetric versus asymmetric in one line each, what ECB leaks, why a broken RNG cannot be patched away.

**Learning Objectives:**
- CED Topic 5.1 · Skill 4.A — Communicate findings precisely enough for another person to reproduce
- CED Topic 5.1 · Skill 1.C — Rank vulnerabilities by risk, not by how interesting they were to find
- CED Topic 5.5 · Skill 2.D — Propose remediation and name the layer it belongs to

**Materials:** Student lab repos (evidence folders), peer-review rubric (one per student), risk-ranking worksheet, the U5 L04 prediction sheets.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Predictions versus reality (8 min):** Hand back the U5 L04 prediction sheets. Ask what was predicted correctly and what was missed entirely. The gap is the lesson: expectations came from the reading, findings came from the app.

3. **Peer review — reproduce the finding (18 min):** Swap repos. For each of the partner's findings, the reviewer must be able to repeat the exploit from the payload and screenshot alone. Anything not reproducible is marked *insufficient evidence* — the harshest and most useful verdict available. Three findings each, timed.

4. **Risk ranking (12 min):** Take the combined findings and rank them by what an attacker gains, not by difficulty. Expect the arguments: stored XSS outranks a login bypass for a site with one admin; an information disclosure that hands over the user list outranks both. Force one agreed ordering per pair.

5. **Remediation plan (5 min):** Pick the top three. For each: the control, the layer (code, configuration, network, policy), and the effort. This is the artefact that distinguishes a report from a list.

6. **Exit ticket (2 min):** "The finding you would fix first if you had one hour, and the reason in one sentence."

**Homework (due 11:59 PM — 3 MCQ at the start of U5 L08):** Revise your own repo: add the missing evidence the reviewer flagged. Unrevised repos lose marks on the lab.

---

## Assessment Notes

- **Graded:** peer-review rubric (participation) plus the revised lab repo. Revision is what gets marked, not the original.
- **"Not reproducible" is a legitimate and common verdict.** Students need to hear it said plainly without it being a personal judgement — that is what a real review does.
- **Risk ranking is the FRQ skill.** Part (c) of most 5.1 prompts asks for prioritisation with justification; this period is where that gets practised out loud.
