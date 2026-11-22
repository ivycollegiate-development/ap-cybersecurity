# U3 L6 — Risk Assessment Framework Worksheet
**Unit 3: Securing Networks** | **Period 6 (Mon Nov 23)** | **TECH DAY**
**AP Cyber 3.1–3.4 | 45 min | Vocab Quiz Dec 1**

---

## Part 1: Risk Matrix Review (5 min)  **Timebox: 8 min**

The risk matrix scores **Risk = Likelihood × Impact** on a 1–5 scale.

| Likelihood \ Impact | 1 (Negligible) | 2 (Minor) | 3 (Moderate) | 4 (Major) | 5 (Catastrophic) |
|---------------------|----------------|-----------|--------------|-----------|------------------|
| **5 (Almost Certain)** | M (5) | H (10) | H (15) | **C (20)** | **C (25)** |
| **4 (Likely)** | M (4) | M (8) | H (12) | H (16) | **C (20)** |
| **3 (Possible)** | L (3) | M (6) | M (9) | H (12) | H (15) |
| **2 (Unlikely)** | L (2) | L (4) | M (6) | M (8) | H (10) |
| **1 (Rare)** | L (1) | L (2) | L (3) | M (4) | M (5) |

**Key:** L = Low (green) · M = Medium (yellow) · H = High (orange) · C = Critical (red)

---

## Part 2: Water-System Case — Risk Register Entry (5 min)

From U3 L1: **Iran-linked hackers hit water systems in 7+ U.S. states (Aug 2026)** — internet-connected chemical-treatment controllers and pressure monitors.

**Source: CISA Alert AA26-XXX, Aug 2026 — internet-connected OT/ICS devices**

| Asset | Threat | Vulnerability | Likelihood (1–5) | Impact (1–5) | Risk Score | Mitigation |
|-------|--------|---------------|------------------|--------------|------------|------------|
| Water treatment controllers | Nation-state actor (Iran) | Internet-connected OT device; no network segmentation | | | | |
| Pressure monitoring sensors | Nation-state actor (Iran) | Exposed to internet; default credentials | | | | |

**Questions:**
1. Why did it take an FBI/EPA advisory to trigger the fix (unplug from internet)?
2. What's the cost of the mitigation vs. the potential impact?

---

## Part 3: ICA Network — Mini Risk Register (15 min)

**Scenario:** You are the student IT security intern at ICA. The network diagram from U3 L1 shows these assets. Build a risk register for **all 5**.

| Asset | Threat | Vulnerability | Likelihood (1–5) | Impact (1–5) | Risk Score (L×I) | Risk Level (L/M/H/C) | One Mitigation |
|-------|--------|---------------|------------------|--------------|------------------|----------------------|----------------|
| **Guest Wi-Fi** (open SSID in lobby) | | | | | | | |
| **Admin PCs** (principal, registrar, business office) | | | | | | | |
| **Server Room** (file server, AD, backup) | | | | | | | |
| **Chromebook Fleet** (300+ student devices, managed) | | | | | | | |
| **Network Printer** (HP LaserJet, internet-accessible via HP ePrint) | | | | | | | |

**Threat library (pick at least 2 per row):**
- Nation-state / APT
- Opportunistic cybercriminal (ransomware, cryptojacking)
- Insider (student, disgruntled staff)
- Script kiddie / automated scanner
- Supply chain / third-party vendor

**Vulnerability library (pick at least 1 per row):**
- Default / weak credentials
- Unpatched OS / firmware
- Internet-exposed service (RDP, SMB, HTTP, printer ePrint)
- No network segmentation / flat network
- Missing encryption (data in transit / at rest)
- Excessive permissions / no least privilege
- No logging / monitoring
- Social engineering susceptibility

---

## Part 4: Rank & Defend (5 min)

**Rank your 5 assets by risk score (highest first):**

1. ________________________________________  Score: ___  Level: ___
2. ________________________________________  Score: ___  Level: ___
3. ________________________________________  Score: ___  Level: ___
4. ________________________________________  Score: ___  Level: ___
5. ________________________________________  Score: ___  Level: ___

**Defend your #1:** In 2–3 sentences, explain why this asset is the highest risk and why your mitigation is the right first investment.
*Sentence stem: "The highest risk is ___ because ___; the control is ___ which reduces likelihood from ___ to ___"*

---

## Part 5: Vocabulary Check

| Term | Definition (your words) | Example from Today |
|------|------------------------|-------------------|
| Likelihood | | |
| Impact | | |
| Risk Matrix | | |
| Risk Register | | |
| Mitigation | | |
| Residual Risk | | |
| **Risk Appetite** | | |
| **Qualitative vs Quantitative** | | |

---

## Homework (due 11:59 PM)

1. Complete any unfinished rows in Parts 2–4.
2. **Vocab Flashcard Set 3:** Create cards for: `likelihood`, `impact`, `risk matrix`, `risk register`, `mitigation`, `residual risk`, `risk appetite`, `qualitative vs quantitative`.
3. **Short answer:** "Why is a printer with HP ePrint enabled a higher risk than most people think?" (3–4 sentences)

---

## Teacher Key (Part 3 — Sample Answers)

| Asset | Threat | Vulnerability | L | I | Score | Level | Mitigation | Residual Risk | Risk Appetite |
|-------|--------|---------------|---|---|-------|-------|------------|---------------|---------------|
| Guest Wi-Fi | Opportunistic criminal, insider | Open SSID, no captive portal, no client isolation | 4 | 3 | 12 | H | WPA3-Enterprise + captive portal + client isolation + guest VLAN | 4 (M) | Low — student data exposure unacceptable |
| Admin PCs | APT, insider | Domain admin creds cached, RDP exposed to LAN, no MFA for local admin | 3 | 5 | 15 | C | MFA for all admin access, tiered admin model, LAPS, disable RDP | 6 (M) | Very Low — domain compromise = org compromise |
| Server Room | APT, ransomware | Flat network (no segmentation), AD unpatched, backup not air-gapped | 3 | 5 | 15 | C | Network segmentation (DMZ, server VLAN, backup VLAN), patch schedule, offline backup | 6 (M) | Very Low — data integrity & availability critical |
| Chromebook Fleet | Student insider, supply chain | Managed but: dev mode enabled on some, Play Store apps unvetted, no USB restriction | 3 | 3 | 9 | M | Disable dev mode, app allowlist, USB block, Chrome Enterprise reporting | 4 (L) | Medium — managed fleet, recoverable |
| Network Printer | Criminal, APT | HP ePrint = internet-exposed HTTP/S, default admin creds, firmware unpatched | 4 | 3 | 12 | H | Disable ePrint, change admin creds, firmware update, printer VLAN no internet | 3 (L) | Low — non-critical asset but internet-exposed |

**Key insight:** Admin PCs and Server Room tie at **Critical (15)** — impact 5 (domain compromise = full org compromise). Guest Wi-Fi and Printer are **High (12)** — likelihood 4 (internet-exposed). Chromebooks are **Medium (9)** — managed fleet lowers likelihood.

*Residual Risk = Likelihood × Impact AFTER mitigation. Risk Appetite = how much residual risk ICA accepts for this asset.*