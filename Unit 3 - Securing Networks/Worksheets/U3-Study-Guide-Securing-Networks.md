# Unit 3 Study Guide — Securing Networks

## How to use this guide

This is the checklist for the Unit 3 test. Work down the tables in order. For each objective, put a tally mark in the **Miss Tally** column every time you get that objective wrong on a practice item, and write the one idea you keep forgetting in **Notes**. At the end, the objectives with the most tallies are your study list — study those first, and stop studying the ones with no tallies.

The test is 45 minutes: 20 multiple-choice questions (30 minutes) and one free-response question (15 minutes) with its rubric printed on the page. You may bring one page of handwritten notes, one side only. That page is worth building carefully — a good sheet is a compressed version of this guide, not a copy of it.

## What the test asks you to do

☐  Identify an attack from its symptoms — what a host, a switch, or a log shows when the attack is running

☐  Explain the mechanism, not just the name — why the attack works and what the attacker gains from it

☐  Read a firewall rule set in order and say which rule decides a given packet

☐  Choose the control that directly addresses a stated weakness, not the control that sounds most secure

☐  Write and evaluate a rule or a design in your own words, with the traffic you must keep permitting named

---

## 3.1 — Network Vulnerabilities and Attacks

| Objective | Description | Miss Tally | Notes / Key Concepts to Review |
|---|---|---|---|
| 3.1.A | Identify common network vulnerabilities and attack vectors |  |  |
| 3.1.B | Explain how adversaries exploit network weaknesses |  |  |
| 3.1.C | Explain how to assess and prioritize network risk |  |  |
| 3.1.D / 3.1.E | Adversary TTPs and network risk assessment applied to a real breach |  |  |

**Key concepts to review**

- **ARP poisoning** — forged ARP replies bind the gateway's IP to the attacker's MAC; the payoff is an on-path position, so the attacker reads other hosts' traffic. Symptom: the gateway IP appearing against two MAC addresses.
- **MAC flooding** — the switch's MAC table is filled with fabricated addresses, so it floods frames out every port; the attacker can then capture traffic meant for one host.
- **DNS spoofing / poisoning** — a forged answer wins the race to the resolver; the user reaches the attacker's server. Control: validate answers (DNSSEC) and query only the internal resolver.
- **DoS vs DDoS** — one source versus many coordinated sources (botnet). Both target availability.
- **Risk = likelihood × impact.** Prioritise by the product, not by how alarming the attack sounds. Inherent risk is before controls; residual risk is what is left after them.
- **Risk treatment** — avoid, transfer, mitigate, accept. Be able to say which one a given decision is.

## 3.2 — Wireless and Managerial Controls

| Objective | Description | Miss Tally | Notes / Key Concepts to Review |
|---|---|---|---|
| 3.2.A | Explain wireless security vulnerabilities and protections |  |  |
| 3.2.B | Identify wireless misconfigurations |  |  |
| 3.2.C | Explain wireless security configurations |  |  |

**Key concepts to review**

- **WPA2-PSK vs WPA3-SAE** — a captured WPA2 handshake can be attacked offline against the passphrase, and one shared passphrase compromises every user; WPA3-SAE removes the offline attack.
- **Evil twin / rogue AP** — an access point that imitates the corporate SSID to harvest credentials. The control that actually stops it is 802.1X with server-certificate validation, so the client refuses an AP that cannot prove it is the real one. Hiding the SSID and MAC filtering are obscurity, not controls.
- **Guest isolation** — separate SSID and VLAN, internet-only rule, so a compromised guest device is not a path into the LAN.
- **Managerial controls** — policy, acceptable use, onboarding and offboarding, training, and audit. Know which control type a given measure belongs to (managerial, operational, technical).

## 3.3 — Segmentation and Zero Trust

| Objective | Description | Miss Tally | Notes / Key Concepts to Review |
|---|---|---|---|
| 3.3.A | Explain segmentation concepts |  |  |
| 3.3.B | Design and justify a segmented network |  |  |
| 3.3.C | Explain zero trust architecture principles |  |  |

**Key concepts to review**

- **Why segment** — the security gain is blast radius: a compromised host cannot reach every other host by default, so lateral movement must cross a control point. Bandwidth and broadcast reduction are side effects, not the reason.
- **DMZ** — public-facing servers reachable from the internet without a rule that also exposes internal hosts; a compromise of the server does not put it on the internal segment.
- **Microsegmentation** — least-privilege east-west rules between individual hosts, even on the same VLAN.
- **Zero trust (NIST SP 800-207)** — no user or device is trusted because of network location; every request is authenticated and authorised against policy. "Never trust, always verify" — trust is not granted once at login and held for a session.
- Be able to draw the segments, name the rules between them, and say what an attacker loses after the change.

## 3.4 — Firewalls

| Objective | Description | Miss Tally | Notes / Key Concepts to Review |
|---|---|---|---|
| 3.4.A | Explain firewall types and functions |  |  |
| 3.4.B | Interpret and evaluate firewall rule sets |  |  |
| 3.4.C | Evaluate firewall configurations against security principles |  |  |

**Key concepts to review**

- **First match wins.** A rule's position decides the outcome; a more specific rule below a broader deny never gets evaluated. This is the trap from the lab.
- **Default deny** — anything not explicitly permitted is blocked, so a new or unknown service is not exposed by accident. Default allow fails open.
- **Stateful vs stateless** — a stateful firewall tracks the session and permits return traffic; a stateless ACL needs an explicit rule for the return path.
- **NGFW** — inspects application content (deep packet inspection, intrusion prevention, TLS decryption) instead of deciding on port and address alone.
- **Insecure protocols** — blocking Telnet closes the plaintext path, but the same service on another port stays reachable unless the host configuration restricts it too. Port blocking is partial.
- **Order matters when you write a rule:** what you block, then the permit you must keep, then the default deny. A rule that breaks the business function is a wrong answer even if it is "more secure".

## 3.5 — Detection and Monitoring

| Objective | Description | Miss Tally | Notes / Key Concepts to Review |
|---|---|---|---|
| 3.5.A | Explain how NIDS and NIPS detect network attacks |  |  |
| 3.5.B | Explain SIEM functions and log correlation |  |  |
| 3.5.C | Apply detection concepts (sensor placement, logging) to a design |  |  |

**Key concepts to review**

- **NIDS vs NIPS** — a NIDS is passive, watches a copy of the traffic (span/mirror port) and alerts; a NIPS sits inline and can drop the offending traffic.
- **Placement decides what you can see.** A sensor on the LAN uplink sees workstation-to-gateway traffic; a sensor before the DMZ sees inbound attempts; a sensor inside the DMZ sees lateral movement.
- **SIEM** — collects and correlates logs from many sources and raises alerts for investigation. It is a detection and investigation platform, not a prevention device at the edge.
- **Thresholds and correlation** — one failed login means nothing; twelve failures for one account followed by a success, out of hours, from a host that normally talks to one server, is an alert.
- Be able to name a signature, place the sensor, name a log source, and give a threshold with an action.

---

## Before you close this guide

☐  Every objective with two or more tallies has a written note in the Notes column

☐  I can explain ARP poisoning, MAC flooding, DNS spoofing, and DoS/DDoS from memory, including what the attacker gains

☐  I can read a three-rule firewall in order and say which rule decides the packet

☐  I can name what a DMZ protects and what it does not

☐  I can state the zero trust principle in one sentence without using the phrase "trust but verify"

☐  I can distinguish a NIDS from a NIPS in one sentence and place each correctly

☐  My one-page handwritten sheet is written, and it contains no more than the ten ideas I actually keep missing
