# U4 L1: Case Study — Stuxnet, a Device-Level Attack (PAPER DAY)

**Unit opener — no HW quiz today.** Three-minute recall instead: name one control you would put on a school laptop before it leaves the building.

**Learning Objectives:**
- 4.1.A Explain device vulnerabilities — name the vulnerability class each device characteristic creates
- 4.1.B Analyze attack surfaces — identify the reachable entry points on an industrial control device
- 4.1.D Evaluate patch management — explain why a vendor patch that was never applied is still a vulnerability

*This is the advance organiser for 4.1 in U4 L2. Nothing here needs to be mastered today; it needs to be recognised on the return day. The malware classes below are the exception — they are taught and assessed on this day.*

**Materials:** Printed Stuxnet case brief (Cyber Case Files, https://nascar-paul.github.io/cyber-case-files/), attack-chain map sheet (one per student), whiteboard. **No computers.** The Winter Break device audit is not discussed as a task today — it was launched in U3 L21 and is due at the start of U4 L2.

---

## Activities

1. **Hook (5 min):** "A uranium enrichment plant, air-gapped, no internet connection. Its centrifuges spin themselves to destruction — and the operators watch their own instruments report everything as normal." Pause. "Nothing was bombed. Nothing was stolen. The machines were told to lie." Ask for the first question students have. Write three on the board and leave them there.

2. **Read the case (10 min):** Students read the printed brief and answer five prompts on the map sheet:
   - What was the target device, and what made it a computer?
   - How did the payload reach a network with no internet connection?
   - What did the malware do to the physical process?
   - Whose software was trusted, and how was that trust used?
   - What did the operators see while it happened?

3. **Direct instruction — map the chain (12 min):** Build the chain on the board with the class, in this order:
   - **Initial access** — an infected USB drive carried by a contractor; the plant was air-gapped, the supply chain was not.
   - **Lateral movement** — unpatched Windows hosts, shared credentials, flat internal network.
   - **Device compromise** — Siemens Step 7 project files and PLC logic replaced; the programmable device accepted the new logic because nothing verified it.
   - **Physical effect** — centrifuge speeds driven outside tolerance while recorded values were replayed to the monitoring system.

   Name the vulnerability class at each hop: **supply chain, unpatched host, flat network, missing integrity verification, monitoring that trusted the device it was monitoring.**

4. **Malware classes (10 min):** Seven classes on the board, each with its delivery mechanism and the control that blocks it — this is the 4.1 malware content and it is assessed here, not later:
   - **Virus** — attaches to a host file, needs the user to run it; blocked by signature AV plus judgement.
   - **Worm** — self-propagates across a network with no user action. **Stuxnet is this one**; ask why a worm and an air gap are not a contradiction.
   - **Trojan** — arrives as something wanted, acts after install; application signing and store review block it only until the user installs from outside the store.
   - **Ransomware** — encrypts and demands payment; offline backups and patching, not AV.
   - **Spyware** — collects and exfiltrates; permission review and EDR.
   - **Rootkit** — hides below the OS's own view; secure boot, integrity monitoring, and often only removal by reimaging.
   - **Adware** — low harm, identical delivery path to the others, which is the point.

   Then one question, out loud: **"Which of these is plausible on the phone in your pocket, and which on the school laptop?"** The lists differ, and saying why is the assessment.

5. **Discussion — "could this happen to a consumer device?" (5 min):** Push past "no, that's industrial." A home router, a smart TV, a printer and a school laptop all run firmware nobody audits, accept updates from one vendor, and sit on a network where every device can reach every other device. Ask which single hop of the Stuxnet chain is cheapest to close at that scale. Expected landing: segmentation and patching cost almost nothing and are skipped anyway.

6. **Exit ticket (5 min):** "Name one device you own that is a computer with no screen, and one thing an attacker could make it do — and which malware class would do it." Collect on paper. This is the seed for 4.1 in U4 L2.

**Homework (due at the start of U4 L2, 23:59 the night before at the latest):** Winter Break device audit per the U3 L21 packet — inventory, per-device attack surface, malware class, authentication, hardening and patching, risk and treatment lines. Bring the paper copy; there is no online submission. Audit Part 3 pre-reads CED 4.1–4.2, so L2 consolidates work already done.

---

## Assessment Notes

- **Collected and recorded:** attack-chain map (completion, not accuracy) and exit ticket. The exit ticket's malware class is the 4.1 malware evidence for the unit test.
- **What the map must show:** the four hops in order, and at least three named vulnerability classes. A chain that starts at "hacker" scores zero regardless of length.
- **Common error:** treating Stuxnet as a story about a virus rather than a story about trust between devices. Redirect to the integrity-verification hop.
- **Pacing:** the discussion is the part that gets cut when the period runs short. Do not cut the exit ticket — it is the only evidence of the 4.1 advance organiser.
