# AP Cybersecurity — Unit 3 Practice Test: Securing Networks

**Ivy Collegiate Academy · December 11, 2026 · 45 minutes · 30 points**

**Practice instrument.** This is scored out of 30 the same way the Unit 3 test is scored, and it is self-scored in class from the answer key. It does not count toward your grade. Its only job is to show you which objective codes you still miss before the test.

**Name:** ____________________________  **Score:** ______ / 30

---

## Instructions

- **One page of handwritten notes allowed**, one side only. Everything else off the desk: no phone, no printed notes, no watch alarms.
- **Section I — 20 multiple-choice questions, 1 point each (20 points).** 30 minutes. The answer grid is collected at 30 minutes, then Section II is handed out.
- **Section II — 1 free-response question (10 points).** 15 minutes. The rubric is printed at the start of the section.
- If a question seems to have two defensible answers, choose the one most **directly** supported by the CED objective named in the question.
- Every question names the objective it tests. Record your missed item numbers on the error-analysis sheet at the end — the codes, not the score, are the useful output.

---

## Section I — Multiple Choice (20 points)

**1.** *(3.1.A)* A switch port left in its default configuration answers negotiation messages from whatever is plugged into it. An attacker plugs in a laptop running switch-spoofing software and the port becomes a trunk carrying every VLAN. Which weakness made this possible?

A. The switch's MAC address table was full
B. Spanning tree was disabled on the port
C. The port was configured as a mirror port
D. Trunk negotiation (DTP) was left enabled on an access port

**2.** *(3.1.C)* A risk register holds four findings. Which one should be remediated first?

A. A reception PC on an unsupported operating system, used only for local label printing
B. A guest Wi-Fi network with no password on a separate VLAN with internet-only access
C. A four-year-old firmware on the internet-facing VPN concentrator with a public working exploit
D. A printer sharing a name with the file server

**3.** *(3.1.B)* A small office router still has its factory administrator password. An intruder logs in, adds a port-forward, and the internal NAS becomes reachable from the internet. Which statement explains the exploitation path most accurately?

A. The NAS firmware was the vulnerability
B. Default credentials gave administrative control, and the attacker used that control to create a new exposure
C. The NAS was compromised by malware
D. Port forwarding is always a vulnerability regardless of credentials

**4.** *(3.1.A)* Workstations suddenly receive a gateway address belonging to a device the attacker controls. Which control most directly prevents this?

A. DHCP snooping on the switch
B. Longer Wi-Fi passphrases
C. Disabling unused switch ports
D. A host-based antivirus update

**5.** *(3.2.B)* A wireless access point has WPS enabled with PIN entry. Why is that a misconfiguration?

A. WPS disables WPA2 encryption
B. WPS PINs are found by brute force in hours, so the passphrase can be recovered without ever attacking the passphrase itself
C. WPS broadcasts the passphrase in every beacon
D. WPS requires a certificate authority

**6.** *(3.2.A)* During business hours, clients in one store disconnect and reconnect constantly. Capture shows a flood of deauthentication frames that the access point did not send. Which weakness does this exploit?

A. Weak pre-shared key
B. No client isolation on the SSID
C. An open guest network
D. Management frames are unauthenticated when protected management frames (802.11w) are not enforced

**7.** *(3.2.B)* An access point is configured for WPA2/WPA3 mixed mode with TKIP legacy support left on for old devices. What is the security consequence?

A. TKIP remains an available cipher, so the network can be held to a deprecated, weak encryption path instead of AES
B. None — WPA3 clients are unaffected
C. The access point stops broadcasting its SSID
D. WPA3 becomes optional for all clients

**8.** *(3.2.C)* A café offers guest Wi-Fi on a separate VLAN. Which additional setting most directly stops one guest device from reaching another guest device?

A. Hiding the SSID
B. A longer passphrase
C. Client isolation (AP isolation) on the guest SSID
D. Turning off DHCP on the guest VLAN

**9.** *(3.3.A)* A factory floor has programmable controllers that must never reach the internet and must be configured from exactly one engineering workstation. Which design meets that requirement with the least complexity?

A. One flat VLAN for the whole building with a host firewall on each controller
B. Moving the controllers onto the office Wi-Fi
C. Giving each controller a public address and filtering at the ISP
D. A separate OT VLAN whose only permitted traffic is the engineering workstation, with no route to the internet

**10.** *(3.3.B)* Administrators currently open RDP directly from their own workstations to every server. Which change reduces the attack surface most?

A. Lengthen the administrators' passwords
B. Rename the RDP port on every server
C. Require administrators to connect through one hardened jump host, and deny server RDP from the workstation VLAN
D. Encrypt RDP with a self-signed certificate

**11.** *(3.3.C)* Which statement is the best description of zero trust as practised, not as advertised?

A. Every request is evaluated against policy using identity and device posture, and a request allowed once is still re-evaluated later in the same session
B. All internal hosts are trusted because they sit behind the firewall
C. Zero trust means removing all firewalls
D. Zero trust means every user has one long-lived credential

**12.** *(3.3.B)* A live wired port in a public lobby is unused. A visitor plugs in and receives an internal address. Which control addresses this most directly?

A. A longer Wi-Fi passphrase
B. Anti-virus on the visitor's laptop
C. 802.1X port authentication with unused ports shut down
D. A separate DNS server for the lobby

**13.** *(3.4.B)* A rule set reads: (1) permit any → any; (2) deny any → 10.0.0.9 tcp/3389; (3) deny any → any. Why does rule 2 have no effect?

A. Rule 3 cancels rule 2
B. Rule 2 is written in the wrong direction
C. Rules are evaluated in reverse order
D. Rule 1 already permits the traffic, and the first matching rule wins, so rule 2 is shadowed and never evaluated

**14.** *(3.4.A)* Which statement correctly distinguishes a host-based firewall from a network firewall?

A. A host-based firewall filters traffic at the endpoint itself, so it still applies when the device leaves the office network
B. A host-based firewall can only block inbound traffic
C. A network firewall protects roaming laptops outside the building
D. They perform identical functions at different speeds

**15.** *(3.4.C)* A perimeter firewall loses power and begins passing all traffic unfiltered until it restarts. What is this behaviour called, and why is the alternative preferred?

A. Fail-closed — it keeps the network available
B. Fail-open — the preferred alternative is fail-closed, so a power event drops traffic instead of silently removing the control
C. Stateful inspection — the preferred alternative is stateless
D. High availability — the preferred alternative is a single device

**16.** *(3.4.C)* A workstation is compromised and begins uploading data to an unfamiliar external address over port 443. Which rule set limits that exfiltration while leaving normal work intact?

A. Permit all outbound, deny all inbound
B. Permit all outbound on 443 and block 80
C. Deny all outbound, permit only what is required — internal DNS, and 443 through the approved web proxy — with logging
D. Deny inbound 443 only

**17.** *(3.5.A)* Which statement best distinguishes signature-based from anomaly-based detection?

A. Signature-based matches known patterns and is precise but blind to novel behaviour; anomaly-based baselines normal behaviour and flags deviation, catching novel activity at the cost of more false positives
B. Signature-based detects only malware files; anomaly-based detects only network traffic
C. Anomaly-based detection needs no baseline
D. Signature-based detection is always better

**18.** *(3.5.C)* Where should a network intrusion detection sensor be placed to see traffic between two internal VLANs on the same switch?

A. On the internet-facing router
B. On a SPAN/mirror port of the switch that carries the inter-VLAN traffic
C. On a workstation in one of the VLANs
D. Between the DHCP server and the switch

**19.** *(3.5.B)* Two log sources feed the SIEM with clocks twelve minutes apart because neither host runs NTP. Why does that break correlation?

A. The SIEM cannot store more than one time format
B. NTP is required for syslog to be encrypted
C. It does not matter if the log levels match
D. Events are ordered by timestamp, so a twelve-minute skew produces a false sequence and can hide a real one

**20.** *(3.5.A)* A NIPS signature fires about 400 times a day, every time the nightly backup runs. What is the correct first action?

A. Disable the signature permanently
B. Ignore the alerts
C. Confirm the backup traffic is benign, then tune or suppress the signature for that known flow so real matches stay visible
D. Raise the alert count to 401

---

## Section II — Free Response (10 points)

**Scenario.** A pharmacy chain runs three stores and one head office. Each store has a flat /24 shared by point-of-sale terminals, staff laptops, and a public Wi-Fi SSID. All three stores use the same WPA2 pre-shared key, with client isolation off. Stores reach head office over a site-to-site VPN. Head office holds the prescription file server and the refill-portal web server, and both sit on the office LAN with the workstations.

Over one week the contractor reports:

- Store 2's access point log shows roughly 300 deauthentication frames per minute during opening hours, none of them sent by the access point.
- A POS terminal at Store 1 resolves about 200 random-looking subdomains per minute under one domain, sent to an external resolver.
- The refill-portal web server accepts MySQL connections (tcp/3306) from Store 1's public Wi-Fi subnet.
- The prescription file server logged nine failed logins for the backup service account, then one success, at 02:40, from a store subnet address.
- A staff laptop at Store 3 held two addresses in the same minute, one from the store DHCP scope and one from an unknown server.

**(a) Identify (2 points).** Name the two techniques most clearly evidenced above, name the indicator that supports each, and label each with its CED objective code.

**(b) Explain (2 points).** Explain how the indicators form one intrusion path from a store network to prescription records. State the step at which the attacker gained the ability to read other hosts' traffic on that store network.

**(c) Wireless fix (2 points).** Name the two wireless configuration changes you would make across all three stores, and state the specific risk each one removes.

**(d) Segmentation (2 points).** Propose the single segmentation change with the largest security gain for this chain, and explain what an attacker can no longer do after the change.

**(e) Detection (2 points).** Name one NIDS signature you would deploy and where you would place the sensor, then name one log source and one alert threshold you would configure in the SIEM for this scenario.

---

### Scoring Rubric — Section II (10 points, 2 per part)

| Part | Points | Full-credit criteria |
|---|---|---|
| (a) | 2 | Names deauthentication flooding / protected-management-frame weakness (300 deauth frames per minute) and DNS tunnelling or data exfiltration over DNS (200 random subdomains per minute to an external resolver) — 1 point each, indicator named and objective code given (3.2.A, 3.1.A) |
| (b) | 2 | Chains in a defensible order: deauth frames push clients onto an attacker-controlled access point (or force reconnection) → shared pre-shared key and no client isolation give on-path visibility → credential capture or reuse → lateral movement over the VPN to the file server → prescription records; identifies the deauth/rogue-AP step (or the rogue DHCP server) as the point where traffic became readable — 1 point chain, 1 point enabling step |
| (c) | 2 | Client isolation on the public SSID (stops guest-to-guest and guest-to-POS traffic) and per-store unique passphrases with WPA3/SAE or 802.1X (stops one leaked key from opening all three stores, and stops offline attack on a shared key) — 1 point per change with the risk it removes |
| (d) | 2 | Separates POS and staff networks from public Wi-Fi at every store, and moves the portal web server out of the office LAN into a DMZ with default-deny between DMZ and LAN; explains that a compromised POS or store Wi-Fi client can no longer reach the file server directly — 1 point design, 1 point consequence |
| (e) | 2 | Names a signature (rate of deauth frames per BSSID, DNS query volume/length to an external resolver, or tcp/3306 from a store subnet) and places the sensor where it sees that traffic (SPAN port on the store uplink or inline before the VPN head end); gives one log source with a threshold and action (e.g. file-server authentication failures > 5 for one account in 5 minutes → alert the on-call technician) — 1 point signature and placement, 1 point log source with threshold |

**Partial credit.** (c) and (e) discriminate: "use WPA3" with no risk named, or an alert with no threshold, earns at most half of that part.

---

## Answer Grid — Section I

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |

---

## Error Analysis — fill this in when you self-score

Mark an X under every item you missed, then count each row. A row with two or more X marks is the objective to review before the test; the total score matters less than which rows are lit.

| Objective | Items | Missed | What I will re-read |
|---|---|---|---|
| 3.1.A–B Network vulnerabilities | 1, 3, 4 |  |  |
| 3.1.C Risk prioritisation | 2 |  |  |
| 3.2.A–B Wireless weaknesses and misconfigurations | 5, 6, 7 |  |  |
| 3.2.C Wireless configuration | 8 |  |  |
| 3.3.A Segmentation concepts | 9 |  |  |
| 3.3.B Designing segmentation | 10, 12 |  |  |
| 3.3.C Zero trust | 11 |  |  |
| 3.4.A Firewall types and functions | 14 |  |  |
| 3.4.B Rule sets | 13 |  |  |
| 3.4.C Configuration evaluation | 15, 16 |  |  |
| 3.5.A Detection methods | 17, 20 |  |  |
| 3.5.B SIEM and log correlation | 19 |  |  |
| 3.5.C Sensor placement | 18 |  |  |
| 3.4/3.5 mixed | 17, 18, 19, 20 |  |  |

One sentence per lit row: name the concept you got wrong, not the question.
