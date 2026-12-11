# U4 L9: 4.3 Protecting Devices — Hardening, Patching, Encryption (TECH DAY)

**⚡ HW Quiz (5 min):** 4 MCQ on hashes, certificate-based auth and token vulnerabilities from U4 L7.

**Learning Objectives:**
- 4.3.A Explain device hardening — the baseline, and why a baseline beats a per-device decision
- 4.3.B Evaluate patch management — cadence, testing, and the cost of an outage window
- 4.3.C Analyze configuration weaknesses — misconfiguration as the failure mode that survives every patch
- 4.3.D Explain encryption at rest and in transit on an endpoint — what full-disk encryption does and does not protect against

**Materials:** Slides, guided notes handout, whiteboard, one printed audit finding per pair (from the Winter Break audit, anonymised). No live systems — the hands-on harden is U4 L11.

---

## Activities

1. **Quiz (5 min):** Collect, do not review yet.

2. **Hook (5 min):** "Every device in this room is patched to some version. Name the version of your phone's OS." Two students will know. "The rest of you are running a device whose patching you have delegated to someone who also does not know." Land: **patching is a process, not a state.**

3. **Direct instruction — the hardening baseline (12 min):** The eight settings that close the most documented attacks for the least effort: remove unused services, disable default accounts, change default credentials, require MFA for remote access, enable the host firewall default-deny, enable disk encryption, enable automatic updates, enable logging. Frame it as a checklist that is *audited*, not a philosophy — the audit is what makes it real.

4. **Direct instruction — patch management (10 min):** Cadence (monthly baseline plus emergency for exploited-in-the-wild), staging, the rollback plan, and the honest trade-off: a fab controller cannot reboot on a schedule, so the compensating control is segmentation and monitoring rather than pretending the patch will land. Distinguish **patch latency** (time to deploy) from **patch debt** (unsupported versions still running).

5. **Direct instruction — encryption at rest and in transit (7 min):**
   - Full-disk encryption with TPM-only key: protects a powered-off stolen device, protects nothing once the machine boots and the attacker has the session.
   - File-level encryption protects specific data from other users on the same host.
   - In transit: TLS with certificate validation on, and the specific failure of pinning a certificate that no one rotates.
   - Say the limit out loud: **encryption does not stop data from leaving through an application that is allowed to read it.**

6. **Activity — stack the layers (7 min):** Pairs take their audit finding and add three layers that would each have to fail before the data is exposed. Then remove one layer and name what the remaining two no longer cover. This is defence in depth scored on *interaction*, not on the number of layers listed.

7. **Exit ticket (4 min):** "Your laptop is stolen while asleep and unlocked. Which control you listed in step 6 fails first, and what would have prevented the exposure?" Collect.

**Homework (due 11:59 PM — 3 MCQ at the start of U4 L10):** Read CED 4.3.D and re-read the U4 L10 FRQ scenario sheet without answering it. Note the two controls you would name first.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Exit ticket scored for the failure order, not the list.
- **The TPM-only point matters.** BitLocker with no PIN and no pre-boot authentication is defeated by a cold-boot or DMA attack class that students should be able to name without prompting by the FRQ.
- **Common errors:** "encryption protects against malware"; "patching prevents all exploits"; listing layers that are all the same layer (three firewalls).
- **Pacing:** if the period is short, drop activity 6 to one finding per table rather than cutting encryption — L10's FRQ is built on it.
