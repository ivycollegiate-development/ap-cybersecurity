# Answer Key — Unit 3 Practice Test (Review Day 3)

**Teacher copy. Do not hand out before Section I is collected.** Students self-score from this key; the rationale beside each item is the part they are meant to read, not just the letter.

**Total: 30 points** — Section I 20 × 1, Section II 10.

---

## Section I — Answer grid

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| D | C | B | A | B | D | A | C | D | C |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
| A | C | D | A | B | C | A | B | D | C |

Answer spread: A 5, B 4, C 6, D 5.

---

## Section I — Rationales

**1 — D (3.1.A).** Trunk negotiation left enabled on an access port lets a device negotiate a trunk and see every VLAN. MAC-table overflow (A) is MAC flooding, a different attack; a mirror port (C) is a monitoring configuration, not the weakness exploited here.

**2 — C (3.1.C).** Priority follows exposure × exploitability × impact. Only (C) is reachable from the internet with a working public exploit — the other three are internal, low-value, or already isolated. Students who pick (A) are ranking by "oldest thing" instead of by reachable risk.

**3 — B (3.1.B).** The chain is default credentials → administrative control → attacker-created exposure. The NAS hardware is not the vulnerability; the unchanged credential is. (D) is the common wrong answer because it treats a feature as a flaw.

**4 — A (3.1.A).** A rogue DHCP server can only hand out a gateway if the switch lets its DHCP offers onto the segment; DHCP snooping drops offers from non-trusted ports. Antivirus (D) does not inspect DHCP.

**5 — B (3.2.B).** WPS PIN space is small enough to brute force in hours, and success returns the actual passphrase — the passphrase strength never mattered. (A) and (C) are false statements about WPS.

**6 — D (3.2.A).** Deauthentication frames are management frames; without 802.11w (protected management frames) they are unauthenticated and trivially spoofed. Note this is the same mechanism a rogue-AP attack uses to push clients off the real AP.

**7 — A (3.2.B).** Allowing TKIP keeps a deprecated cipher available, so a client can be held on a weaker path instead of AES-CCMP. This is a downgrade exposure, not a total loss of encryption — which is why (B) overstates it.

**8 — C (3.2.C).** Client isolation is the setting that governs station-to-station traffic at the AP. Hiding the SSID (A) is not a control; a longer passphrase (B) does nothing against an authenticated guest.

**9 — D (3.3.A).** OT segmentation requires one narrow permitted path (the engineering workstation) and no internet route. (A) leaves every controller reachable; host firewalls alone are the wrong control for "must not reach the internet."

**10 — C (3.3.B).** A jump host plus a deny from the workstation VLAN removes the direct path — the attack must now cross and authenticate at a single controlled point. Renaming a port (B) is obscurity, not a control.

**11 — A (3.3.C).** Zero trust = per-request authentication and authorisation on identity and device posture, continuously re-evaluated. (C) and (D) are the two most common misreadings.

**12 — C (3.3.B).** 802.1X authenticates the port before it passes traffic, and unused ports should be administratively down. Passphrases (A) are irrelevant to a wired port.

**13 — D (3.4.B).** First match wins; a broad permit placed above a specific deny shadows it and the deny is never evaluated. This is the shadowing failure, and it is why rule order is a security property.

**14 — A (3.4.A).** A host-based firewall lives on the endpoint, so it still applies off-network — its distinguishing advantage. (C) is backwards: a network firewall does not protect a laptop at a café.

**15 — B (3.4.C).** Passing traffic on failure is fail-open; a perimeter firewall should fail closed, so a power event costs availability instead of silently removing the control. This is the one place where losing service is the correct outcome.

**16 — C (3.4.C).** Egress default-deny with explicit permits (internal DNS, 443 through the approved proxy) plus logging is the only option that limits exfiltration. (A) permits everything outbound, which is the failure being fixed.

**17 — A (3.5.A).** Signatures are precise against known patterns and blind to novel behaviour; anomaly detection baselines normal behaviour, catching novel activity with more false positives. (C) is the trap — a baseline is the entire mechanism.

**18 — B (3.5.C).** Inter-VLAN traffic crosses the switch's internal routing path, so a SPAN/mirror port on that switch is the only listed position that sees it. A router port (A) misses east-west traffic entirely.

**19 — D (3.5.B).** The SIEM orders events by timestamp; skewed clocks produce false sequences that can hide a real one. This is why NTP is treated as a security control, not housekeeping.

**20 — C (3.5.A).** Confirm benign, then tune or suppress for that known flow. Disabling the signature (A) removes real coverage, and ignoring it (B) is how alert fatigue becomes a blind spot.

---

## Section II — Model answers and scoring

| Part | Points | Model answer |
|---|---|---|
| (a) | 2 | Deauthentication flooding / unprotected management frames — 300 deauth frames per minute not sent by the AP (3.2.A). DNS tunnelling or exfiltration over DNS — ~200 random subdomains per minute to an external resolver (3.1.A). Also creditable: rogue DHCP server (unknown server handing out an address, 3.1.A). |
| (b) | 2 | Deauth frames push staff and POS clients off the legitimate AP; with one shared pre-shared key and client isolation off, the attacker's AP (or an on-path position) reads the traffic and captures credentials; the captured or reused credential is then used over the site-to-site VPN against the file server, whose backup service account takes nine failures and one success at 02:40; prescription records are reachable from there. The enabling step is the deauth → rogue-AP/on-path stage (equally creditable: the rogue DHCP server assigning itself as gateway). |
| (c) | 2 | Client isolation on the public SSID — removes guest-to-guest and guest-to-POS traffic. Per-store unique passphrase plus WPA3/SAE or 802.1X — removes the single-leaked-key-opens-all-three-stores exposure and the offline attack on a shared key. One point each, risk must be named. |
| (d) | 2 | Separate POS and staff traffic from public Wi-Fi at each store, and move the refill-portal server into a DMZ with default-deny between DMZ and LAN. After the change a compromised POS, guest device, or portal host cannot reach the file server directly — every path crosses a control point. One point for the design, one for the consequence. |
| (e) | 2 | Signature: deauth frame rate per BSSID (threshold, e.g. > 20 per minute), DNS query volume or length to an external resolver, or tcp/3306 from a store subnet. Sensor placement: SPAN port on the store uplink, or inline ahead of the VPN head end. SIEM: file-server authentication failures for one account > 5 in 5 minutes → alert the on-call technician, with the source subnet recorded. One point for signature + placement, one for log source + threshold. |

**Partial credit.** (c) and (e) are the discriminating parts. "Use WPA3" with no risk named, or an alert with no threshold and no action, earns at most half of that part. A technically correct answer with no indicator quoted from the scenario earns no more than half on (a) and (b).

**Section II total on the real test.** If a student scores 4/10 here, the same responses on the graded test would earn roughly the same — the rubric is the test's rubric.

---

## Scores to expect

- 26–30: ready. Review only the rows lit on the error sheet.
- 20–25: one objective group is weak; target it in the remaining review time rather than re-reading the whole unit.
- 14–19: two or three groups are weak. Prioritise 3.3 and 3.4 — they carry the FRQ.
- Below 14: the unit has not landed. Re-read the study guide section by section and redo this instrument; do not spend the remaining time on new material.

## What to do with the class data

Collect the error sheets, not the papers. Tally the X marks per objective row:

- Any row lit by more than half the class gets 10 minutes of direct re-teaching before the test.
- Rows lit by one or two students get a private note naming the concept, not the item.
- If (c) or (e) on the FRQ is weak across the class, re-teach "name the control, name the risk it removes" as a sentence pattern — those two parts are where the graded rubric separates students.
