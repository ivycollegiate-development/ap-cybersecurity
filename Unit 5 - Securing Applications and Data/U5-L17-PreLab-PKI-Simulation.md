# U5 L17: Pre-Lab — PKI Simulation Lab Prep (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — what a 404 flood indicates, what DLP cannot see, what an intermediate CA signs.

**Learning Objectives:**
- CED Topic 5.4 · Skill 2.C — Trace a certificate chain and predict what breaks when a link is removed
- CED Topic 5.4 · Skill 1.D — Explain revocation and the failure mode of an unrevoked, compromised CA
- CED Topic 5.4 · Skill 3.D — Plan the lab: which certificate to issue, which to forge, which to revoke

**Materials:** Three printed certificate sets; the NCIC worksheet part 2 (timeline); PKI lab command sheet; whiteboard for the chain.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **NCIC timeline, carried over (12 min):** Finish the timeline section — probe window, first success, exfiltration, and the gap between detection and response. Then the question the worksheet ends on: which of those four moments should a control have interrupted?

3. **Chain trace, from paper (15 min):** Three printed chains — a normal one, one with a missing intermediate, one with an expired leaf. For each: who signed whom, what the client checks, and what the browser would do. The missing-intermediate case is the one that produces real confusion and real outages.

4. **Compromised CA prediction (10 min):** "A root CA's private key is compromised. You revoke it at 09:00. What breaks, in what order, and how long does it stay broken?" Push for the uncomfortable answer: revocation is only as good as the clients checking it, and the blast radius is every certificate under that root.

5. **Lab briefing (4 min):** U5 L20's tasks, read aloud: create a root, an intermediate, and a leaf; verify the chain; deliberately break it and read the error; then issue a certificate for the wrong hostname and observe the rejection. Command sheet goes home.

6. **Exit ticket (4 min):** "The verification step you would remove to make it fail, chosen deliberately, and what the error would say."

**Homework (due 11:59 PM — command sheet ready for U5 L20):** Finish the NCIC worksheet and the chain-trace sheet.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Chain-trace and NCIC part 2 collected — this closes the two-period case study.
- **Hostname verification is the item students skip.** A certificate can be perfectly valid and still not be for the site you are on; make them say it out loud.
- **The lab is four periods away.** Keeping the command sheet warm matters more than covering the material twice.
