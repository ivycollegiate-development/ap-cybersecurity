# U4 L2: 4.1 Device Vulnerabilities — What Counts as a Computing Device? (TECH DAY)

**⚡ Graded HW quiz (5 min, 10 pts):** 5 MCQ on the Winter Break device audit — attack surface definition, vulnerability versus exploit, CVE versus CVSS, patch management, end-of-life. Counts toward the term grade; the audit packet itself is collected first, before the quiz is handed out.

**Learning Objectives:**
- 4.1.A Explain device vulnerabilities and the classes they fall into — unpatched firmware, default credentials, end-of-life hardware, supply chain, misconfiguration
- 4.1.B Analyze attack surfaces — enumerate the reachable entry points of a device and rank them
- 4.1.C Explain the relationship between vulnerabilities and attack surface — a vulnerability is only exploitable if the surface reaches it

**Materials:** Collected audit packets, slides, guided notes handout, `References/U4-Vocabulary-Reference.md` (printed class set), whiteboard.

---

## Activities

1. **Collect and quiz (8 min):** Audit packets in first, name on the line, no late collection after this period without a makeup conversation. Quiz immediately after — the audit is the studied material, so the quiz is retrieval, not a new assessment surface.

2. **Hook (4 min):** Hold up a phone, then describe a $30 smart plug: a processor, memory, firmware, a network interface, and no screen. "Which one is the computer?" Land the definition students will use all unit: **a computing device is a processor running instructions, with memory, attached to a network, whose behaviour can be changed without physical access.** The screen is not the point. The update path is.

3. **Direct instruction — device classes and their surfaces (12 min):**
   - **Endpoint** (laptop, desktop) — largest data surface, user-installed software, credentials cached locally.
   - **Mobile** — sandboxed and encrypted by default, so the surface narrows to the account, the app store identity and the backup.
   - **IoT / consumer** — one vendor firmware, rarely patched, default credentials still shipped, cloud account is the real boundary.
   - **OT / ICS** — long service life, patching requires downtime, physical consequence. This is the Stuxnet class from L1.
   - **Network gear** — the highest-leverage surface in a home or school, and the least visited. An admin panel nobody has logged into since 2019 is a documented vulnerability with a public exploit.

4. **Direct instruction — vulnerability classes (8 min):** Unpatched software, default or shared credentials, end-of-life hardware and firmware, supply chain compromise, misconfiguration (exposed services, permissive sharing, disabled screen lock). For each, the control that closes it — and say which ones cost money versus which cost ten minutes.

5. **Activity — 4.1.C, surface versus vulnerability (13 min):** Pairs take two audit findings and answer: is this a vulnerability with no reachable surface, or a surface with a known vulnerability behind it? Then rank three devices from their own audit by **reachable** vulnerability, not by count of findings. A drawer full of old phones is not a risk; the one on the guest Wi-Fi with a 2019 firmware is.

6. **Exit ticket (5 min):** "Take your highest-ranked device. Name its surface, the vulnerability behind that surface, and the one control that closes it." Collect.

**Homework (due 11:59 PM — 3 MCQ at the start of U4 L3):** Read CED 4.1.C and 4.1.D. Bring your audit finding for the device you ranked highest; L3's pre-lab uses it as the example when predicting which authentication method is weakest.

---

## Assessment Notes

- **Graded:** audit packet (completion and the risk/treatment lines per U3 L21) and the 5-MCQ quiz, 10 pts.
- **Exit ticket is the unit's first 4.1.C evidence.** Score for the three-part structure — surface, vulnerability, control — not for which device was chosen.
- **Watch for:** students listing every known CVE on a device instead of the ones its surface reaches. That is the misconception 4.1.C exists to kill, and it recurs on the unit test.
- **Pacing:** the audit collect-and-quiz block is fixed at 10 minutes. If the period is short, cut activity 5 to one device per pair rather than dropping the exit ticket.
