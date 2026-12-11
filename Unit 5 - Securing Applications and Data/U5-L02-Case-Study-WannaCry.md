# U5 L02: Case Study — WannaCry and the Application Layer (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — SQLi family identification, stored versus reflected XSS, what CSRF exploits.

**Learning Objectives:**
- CED Topic 5.1 · Skill 1.B — Trace an attack that began at the application layer
- CED Topic 5.1 · Skill 1.D — Distinguish the vulnerability that was exploited from the conditions that made it catastrophic
- CED Topic 5.5 · Skill 2.B — Identify the controls that would have broken the chain

**Materials:** WannaCry timeline handout (two pages, printed), map of the 2017 spread, the attack-chain worksheet, class set of sticky notes.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Cold open (5 min):** "In under two days this encrypted more than 200,000 machines in 150 countries, including hospitals that had to turn ambulances away. The patch existed. What actually failed?" Do not name it yet.

3. **Timeline build (15 min):** Hand out the timeline in fragments, out of order — one event per pair. Students construct the sequence on the board, using the real names — EternalBlue exploiting MS17-010 in SMBv1: vulnerability disclosed and patch (MS17-010) released in March → patch not applied across the NHS estate → exploit tool leaked from an intelligence cache → worm release → kill switch registered → spread stops. The two facts that matter: **the patch was eight weeks old**, and the worm needed no user click. The EternalBlue timing question students must answer at the end of this step: how long the exploit existed before the patch, and how long the patch existed before the attack — two different numbers, and the second one is the failure.

4. **Attack-chain labelling (15 min):** On the worksheet, label each stage with the CED topic it belongs to — 5.1 application vulnerability (the SMB flaw), 5.2 managerial control (unpatched estate, no asset inventory), 5.3/5.4 cryptography (the ransomware's own encryption), 5.6 detection (what the first hour looked like). Students often try to file the whole incident under "malware"; the exercise forces the split.

5. **Discussion — the two-mistake rule (6 min):** Every serious breach in this unit has a code defect *and* an organisational failure. Ask which one the media covered and which one got the funding afterwards. Close on the honest answer: both were fixable, and neither was fixed.

6. **Exit ticket (4 min):** "Name the single control that would have prevented the majority of the damage, and the reason it was absent."

**Homework (due 11:59 PM — 3 MCQ at the start of U5 L03):** One paragraph: which CED topic best explains why the damage was so wide, and why. Bring it written, not mental.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Attack-chain worksheet collected and marked for topic labelling — this is the skill the test's FRQ will ask for.
- **Do not let this become a history lesson.** The period earns its place only if students can transfer the shape: disclosed, patched, unpatched, exploited, amplified by scale.
- **WannaCry is not Unit 4 material.** It appears here because the entry point and the propagation were application and OS-service level; resist re-teaching the malware taxonomy.
