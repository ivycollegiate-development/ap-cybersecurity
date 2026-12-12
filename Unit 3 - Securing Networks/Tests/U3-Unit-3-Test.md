# AP Cybersecurity — Unit 3 Test: Securing Networks

**Ivy Collegiate Academy · 45 minutes · 30 points**

**Name:** ____________________________  **Class:** __________  **Score:** ______ / 30

---

## Instructions

- **One-page handwritten study sheet allowed.** No phone, no printed notes, no watch alarms. The study sheet must be your own handwriting, one side of one sheet, and it is collected with the test.
- **Section I — 20 multiple-choice questions, 1 point each (20 points).** You have 30 minutes for this section; when time is called, stop and turn to Section II. Record your answers on the grid on the last page; the whole packet is collected at the end.
- **Section II — 1 free-response question (10 points).** 15 minutes. The rubric is printed at the start of the section.
- If a question seems to have two defensible answers, choose the one most **directly** supported by the CED objective named in the question.

---

## Section I — Multiple Choice (20 points)

**1.** A workstation on the office LAN begins sending unsolicited replies that claim the default gateway's IP address belongs to the workstation's own MAC address. Within a minute, other hosts send their outbound traffic to that workstation. Which attack does this describe?

A. DNS spoofing
B. MAC flooding
C. ARP poisoning
D. VLAN hopping

**2.** An attacker on the same subnet answers a user's DNS query before the real resolver does and returns the address of a server the attacker controls. The user types the bank's domain and reaches the attacker's page. Which mechanism is at work, and which control most directly prevents it?

A. DNS spoofing — validating answers with DNSSEC and sending queries only to the internal resolver
B. ARP poisoning — enabling switch port security
C. MAC flooding — pruning unused VLANs
D. On-path attack — relying on TLS alone

**3.** A switch's MAC address table is filled with thousands of fabricated source addresses. Frames destined for hosts the switch no longer has an entry for are now flooded out every port. What does the attacker gain?

A. Administrative access to the switch
B. Persistence across a reboot
C. A denial of service against the default gateway only
D. The ability to read frames that should have been delivered to a single port

**4.** Which statement correctly distinguishes a DoS attack from a DDoS attack?

A. A DoS attack targets availability; a DDoS attack targets confidentiality
B. A DoS attack comes from one source; a DDoS attack coordinates many sources, often a botnet
C. A DoS attack requires credentials; a DDoS attack does not
D. A DoS attack is always volumetric; a DDoS attack is always application-layer

**5.** A technician runs `arp -a` on a user's machine and sees the gateway IP mapped to two different MAC addresses in the space of ten minutes. Which conclusion is best supported?

A. The gateway is load-balancing
B. The switch has overflowed its MAC table
C. The host's ARP cache is being poisoned by a second device claiming the gateway IP
D. The DNS resolver is misconfigured

**6.** Which weakness of WPA2-PSK makes it weaker than WPA3-SAE for a network whose passphrase is shared with every employee?

A. A captured handshake can be attacked offline against the passphrase, and one leaked passphrase compromises every user
B. WPA2-PSK cannot encrypt traffic
C. WPA2-PSK does not support 802.1X
D. WPA2-PSK requires a certificate authority

**7.** A wireless network in a lobby advertises the same SSID as the corporate network and presents a login page asking for corporate credentials. Which control most directly prevents a user from handing over credentials to it?

A. Hiding the SSID
B. MAC address filtering
C. Longer WPA2 passphrases
D. 802.1X with server-certificate validation, so the client refuses to authenticate to an AP that cannot prove it is the real one

**8.** Why is guest Wi-Fi placed on its own VLAN with a firewall rule that permits only internet-bound traffic?

A. To improve wireless throughput
B. To keep guest devices from reaching internal file servers and management interfaces, so a compromised guest device is not a path into the LAN
C. To satisfy the requirement that guests use a different DNS server
D. To prevent guests from using HTTPS

**9.** A flat network of 60 hosts is split into three VLANs with an ACL between them. Which benefit is the primary security gain?

A. Total bandwidth increases
B. Broadcast traffic is eliminated
C. A compromised host can no longer reach every other host by default, so lateral movement must cross a control point
D. Address assignment becomes automatic

**10.** A web server that customers must reach from the internet is placed in a DMZ rather than on the internal LAN. What does the DMZ accomplish?

A. Inbound traffic reaches the server without a rule that also exposes internal hosts, and a compromise of the server does not put it directly on the internal segment
B. It encrypts all traffic to the server
C. It removes the need for a firewall rule
D. It makes the server immune to exploitation

**11.** Which statement best captures zero trust as described in NIST SP 800-207?

A. Trust every device inside the perimeter and verify only external users
B. Replace all firewalls with identity providers
C. Trust is established once at login and holds for the session
D. No user or device is trusted by virtue of network location; every request is authenticated and authorized against policy

**12.** A finance workstation and an HR workstation sit on the same VLAN. A rule is added so that the finance host can reach only the finance file server. Which concept does this illustrate?

A. Network address translation
B. Microsegmentation / least-privilege east-west control
C. Fail-open design
D. Implicit allow

**13.** A firewall's rule set is, in order: (1) deny any → 10.0.0.5 tcp/22; (2) permit 10.20.1.0/24 → 10.0.0.5 tcp/22; (3) deny any → any. An administrator at 10.20.1.40 tries SSH to 10.0.0.5. What happens?

A. The connection is denied by rule 1, because the first matching rule wins
B. The connection is permitted by rule 2
C. The connection is denied by rule 3 only
D. The firewall permits the connection because rule 2 is more specific

**14.** Why is default-deny considered more secure than default-allow?

A. It is faster to evaluate
B. It requires fewer rules
C. Anything not explicitly permitted is blocked, so a new or unknown service is not exposed by accident
D. It eliminates the need for logging

**15.** A stateful firewall permits an outbound request from an internal host to a web server and then permits the returning packets. A stateless ACL on the same path would require what?

A. Nothing — stateless ACLs track sessions automatically
B. An explicit rule permitting the return traffic, because no session state is kept
C. TLS decryption
D. A separate DNS rule only

**16.** Which capability distinguishes a next-generation firewall (NGFW) from a traditional port-based firewall?

A. It can block by IP address
B. It does not need rules
C. It replaces the need for segmentation
D. It inspects application content — deep packet inspection, intrusion prevention, and TLS decryption — instead of deciding on port and address alone

**17.** Which statement correctly distinguishes a NIDS from a NIPS?

A. A NIDS blocks traffic; a NIPS only logs
B. A NIDS is host-based; a NIPS is cloud-based
C. A NIDS is passive and alerts on a copy of the traffic; a NIPS sits inline and can drop the offending traffic
D. They are the same device with different names

**18.** Which description of a SIEM is correct?

A. It collects and correlates logs from many sources and generates alerts for investigation
B. It prevents intrusions at the network edge
C. It replaces the need for endpoint antivirus
D. It encrypts stored data

**19.** A SIEM shows a workstation authenticating to five different servers with a service account between 02:10 and 02:40, all successful, from a host that normally talks to only one file share. Which interpretation is best supported?

A. A backup job ran normally
B. The SIEM is malfunctioning
C. The user was working late, so no action is needed
D. Credential misuse and lateral movement are plausible and require investigation

**20.** Telnet is blocked at the firewall while SSH is permitted. Which statement about that control is accurate?

A. Blocking the port eliminates the risk entirely
B. It removes the plaintext remote-administration path, but the same service on another port would still be reachable unless the rule set and the host configuration both restrict it
C. SSH cannot be attacked
D. Telnet and SSH use the same port

---

## Section II — Free Response (10 points)

**Scenario.** An accounting firm in Taichung has 20 workstations, one internal file server holding client tax records, one web server that publishes the firm's client portal, and one wireless network used by staff and visitors. Last week the IT contractor reported the following:

- A workstation in the audit team began sending large numbers of DNS queries to an external resolver at 8.8.8.8, roughly 40 queries per minute, mostly for long random-looking subdomains under one domain.
- Several workstations reported that their default gateway's MAC address had changed.
- The web server in the DMZ was reachable from the internal network on TCP 3389, and a successful login from an internal workstation was recorded at 03:12.
- The file server logged 12 failed logins for a service account followed by one success, from the audit-team workstation.
- The firm has a single flat /24 for all 20 workstations plus the file server; the web server sits on the same subnet.

**(a) Identify the attack (2 points).** Name the two attack techniques most clearly evidenced above and state which indicator supports each. Label each with the CED objective area it belongs to.

**(b) Explain the chain (2 points).** Explain how the indicators fit together into one intrusion path, from the first compromised workstation to the exposure of client records. Identify the step at which the attacker gained the ability to read other hosts' traffic.

**(c) Firewall rules (2 points).** Write two specific rules you would add and state what each blocks. For each rule, name the traffic it permits that must be kept.

**(d) Segmentation (2 points).** Propose the segmentation change with the largest security gain for this firm, and explain what an attacker can no longer do after the change.

**(e) Detection (2 points).** Name one NIDS signature and where you would place the sensor, then state one log source and one alert threshold you would configure in the SIEM for this scenario.

---

### Scoring Rubric — Section II (10 points, 2 per part)

| Part | Points | Full-credit criteria |
|---|---|---|
| (a) | 2 | Names DNS tunnelling/exfiltration (long random subdomains at high rate to an external resolver) and ARP poisoning (gateway MAC change) — 1 point each, with the supporting indicator named |
| (b) | 2 | Chains the indicators in a defensible order (initial compromise → ARP poisoning gives on-path visibility → credential capture/misuse → lateral movement to the web server via 3389 → access to client records), and identifies ARP poisoning as the step that enabled reading other hosts' traffic — 1 point for the chain, 1 for the enabling step |
| (c) | 2 | Two rules that are specific and ordered correctly: block internal → DMZ tcp/3389 (keeping 443 for the portal) and block LAN → 8.8.8.8 udp/53 (keeping internal resolver traffic) — 1 point per rule with the retained permit named |
| (d) | 2 | Proposes moving the web server to a DMZ segment with default-deny between DMZ and LAN, and separating workstations from the file server by VLAN/ACL; explains that a compromised workstation or web server can no longer reach the other segment directly — 1 point for the design, 1 for the consequence |
| (e) | 2 | Names a signature (e.g. DNS query length/volume to an external resolver, or RDP from a workstation subnet to a DMZ host), places the sensor where it sees that traffic (span port on the LAN uplink / inline before the DMZ), and gives one log source with a threshold and action (e.g. file-server authentication failures > 5 for one account in 5 minutes → alert on-call) — 1 point for signature + placement, 1 for log source + threshold |

**Partial credit.** (c) and (e) are the discriminating parts: a general "block bad traffic" rule or an alert with no threshold earns at most half of that part.

---

## Answer Grid — Section I

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |

| 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |

**Score:** Section I ______ / 20 + Section II ______ / 10 = **______ / 30**
