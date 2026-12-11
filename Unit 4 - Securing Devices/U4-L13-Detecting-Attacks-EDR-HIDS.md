# U4 L13: 4.4 Detecting Attacks on Devices — Antivirus, EDR, HIDS (TECH DAY)

**⚡ HW Quiz (5 min):** 4 MCQ on host IDS, file integrity monitoring and detection concepts from U4 L12.

**Learning Objectives:**
- 4.4.A Explain detection methods on an endpoint — signature, heuristic, behavioural — and the failure mode of each
- 4.4.B Compare antivirus, EDR and HIDS by what each can see and what each can do about it
- 4.4.C Analyze detection coverage — name what a given stack would miss on a scenario already studied in this unit

**Materials:** Slides, guided notes handout, whiteboard, printed scenario cards (three, from U3/U4 incidents), `References/U4-Vocabulary-Reference.md` (detection rows).

---

## Activities

1. **Quiz (5 min):** Collect, do not review yet.

2. **Hook (4 min):** "Antivirus has been installed on every school laptop for twenty years. Ransomware still arrives." Ask what the AV was doing. Land: **signature detection answers 'have I seen this before', and the attacker's entire job is to make the answer no.**

3. **Direct instruction — three detection methods (10 min):**
   - **Signature** — cheap, precise, blind to anything new or repacked. Fails first against a targeted attack.
   - **Heuristic** — rules about suspicious structure; catches variants, produces false positives.
   - **Behavioural** — watches process, file and network activity against a model of normal; catches novel attacks, needs a baseline, and alerts on legitimate work too.

4. **Direct instruction — the three tools (12 min):**
   - **Antivirus** — files and executables at rest and on access. Sees the payload, not the intrusion.
   - **HIDS** — host-level integrity and log monitoring: file hashes, auditd, registry, auth logs. Sees the *change*, which is why the auditd misconfiguration from U4 L8 is a detection failure and not just a logging one.
   - **EDR** — continuous telemetry (process trees, command lines, network connections), with response actions: isolate host, kill process, pull the artefact.
   Then the comparison students must be able to make in one sentence: **AV says whether a file is known-bad; EDR says what the machine did and lets you act on it; HIDS says what changed on the machine.**

5. **Activity — coverage gaps (10 min):** Three scenario cards. For each, students write the one technique in it that the stated stack would miss and why. Expect: living-off-the-land binaries against AV; an in-memory payload against file-based scanning; a slow credential-harvesting session against a stack with no authentication telemetry.

6. **Direct instruction — the alert problem (5 min):** False positive rate, alert fatigue, and why an unstaffed EDR is worse than none: it produces a record of the intrusion nobody read. Connect to U4 L11's hardening — fewer legitimate changes means fewer alerts that look like attacks.

7. **Exit ticket (4 min):** "Name one detection your home devices do not have, and the attack from this unit it would have caught." Collect.

**Homework (due 11:59 PM — completed worksheet at the start of U4 L14):** Read the U4 L14 current-event article packet when it is issued. The map in Part 1 requires one technique per tactic, so arrive with the ATT&CK tactic order known.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Exit ticket scored for a named detection plus a named attack from this unit, not for a product.
- **Common errors:** "EDR is antivirus with a dashboard"; "HIDS detects network attacks" (that is NIDS, Unit 3); treating a high false-positive rate as a tuning problem rather than a staffing one.
- **Pacing:** step 6 is the first thing to cut. Detection coverage in step 5 is what the test asks.
