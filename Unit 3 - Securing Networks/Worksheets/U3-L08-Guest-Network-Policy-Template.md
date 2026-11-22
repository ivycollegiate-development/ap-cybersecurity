# U3 L8 — ICA Guest Network Policy Template
**Unit 3: Securing Networks** | **Period 8 (Wed Nov 25)** | **TECH DAY**
**45-min pacing: A/B 10 min, C/D 10 min, E/F 8 min, G 10 min, H 7 min**

---

## Instructions
Work in your assigned group (3 students = 1 group). Complete all sections. This policy will be reviewed by another group in U3 L12 (Peer Review: Segmentation Findings) and must be specific enough to implement.

**Policy Owner:** ___________________________ (student name)  
**Review Date:** ___________________________  
**Version:** 1.0

---

## Section A: Who Gets Guest Access

| User Category | Access Level | Justification | Approval Required |
|---------------|--------------|---------------|-------------------|
| Parents / visitors (campus events) | | | |
| Substitute teachers / guest lecturers | | | |
| Vendor / contractor technicians | | | |
| Student personal devices (BYOD — phones, tablets) | | | |
| Alumni / visiting scholars | | | |
| Conference / workshop attendees | | | |
| **Other:** _______________________ | | | |

**Required (core): students, teachers, admins, visitors | Extension: contractors, vendors, alumni**

**Default rule:** All guest access requires **explicit sponsor** (ICA staff member) who assumes responsibility for the guest's network behavior.

---

## Section B: Authentication Method

| Method | Selected? (✓) | Configuration Details | Why / Why Not |
|--------|---------------|----------------------|---------------|
| **Captive Portal** (email + SMS OTP) | | | |
| **Captive Portal** (social login — Google/Microsoft) | | | |
| **WPA3-Personal (SAE)** — shared passphrase rotated weekly | | | |
| **WPA3-Enterprise (EAP-TLS)** — certificate per guest | | | |
| **MAC Authentication Bypass (MAB)** — pre-registered devices only | | | |
| **No authentication** (open — NOT RECOMMENDED) | | | |

**Required:** At minimum, **captive portal with sponsor-vouched identity** + **session logging**. WPA3-Personal acceptable only for short-term events with rotating passphrase.

**Configuration guidance:**  
- **WPA3-Personal:** rotate passphrase weekly  
- **WPA3-Enterprise:** cert per guest  
- **Captive Portal:** sponsor-vouched email+SMS OTP

---

## Section C: Restrictions

| Restriction | Enforced? (✓) | Technical Implementation | Notes |
|-------------|---------------|--------------------------|-------|
| **Internet only** — no access to internal VLANs (staff, servers, IoT, admin) | | Firewall rule: Guest VLAN → DENY all RFC1918 except DNS/DHCP | |
| **Bandwidth cap** per device | | | e.g., 10 Mbps down / 5 Mbps up |
| **Time limit** per session | | | e.g., 4 hours, then re-auth |
| **Content filtering** (DNS-based) | | | Block: malware, phishing, adult, gambling, P2P |
| **Protocol blocking** (no P2P, no Tor, no VPN) | | | DPI / application awareness on NGFW |
| **Device isolation** (client isolation / AP isolation) | | | Prevent guest-to-guest traffic |
| **Logging** — all sessions (MAC, IP, auth time, bytes, URLs) | | | Syslog to SIEM, retention 90 days |
| **Geo-blocking** (high-risk countries) | | | Alert only — do not block (visitors may travel) |

---

## Section D: Acceptable Use Rules (Guest-Facing)

*Posted on captive portal splash page — guest must click "I Agree" before access.*

1. **Authorized use only** — This network is for ICA-related activities. Personal streaming, gaming, large downloads, and cryptocurrency mining are prohibited.
2. **No illegal activity** — No copyright infringement, no accessing prohibited content, no attacking other systems.
3. **No network interference** — Do not run scanners, sniffers, rogue APs, or DHCP servers.
4. **Device requirements** — Your device must have current OS patches, active antivirus/EDR, and no known malware.
5. **No expectation of privacy** — All traffic is logged and may be reviewed for security purposes.
6. **ICA is not liable** — For data loss, device damage, or service interruption.
7. **Violation = immediate revocation** — Sponsor notified; future access requires IT director approval.

**Acknowledgment:** ☐ I have read and agree to the above.  
**Guest signature (digital):** ___________________________  
**Date/Time:** ___________________________

---

## Section E: Session Time Limits

| User Category | Max Session Duration | Re-auth Required | Auto-disconnect Idle Timeout |
|---------------|---------------------|------------------|------------------------------|
| Parents / visitors | | | |
| Substitute teachers | | | |
| Vendors / contractors | | | |
| Student BYOD | | | |
| Alumni / scholars | | | |
| Conference attendees | | | |

**Default:** 4 hours active / 30 min idle → re-auth. Vendor sessions: 8 hours with sponsor present.

---

## Section F: Disclaimer / Logging Notice

*Posted on captive portal and in visitor check-in materials.*

> **ICA Guest Network — Monitoring Notice**
>
> By connecting to this network, you consent to:
> - Logging of your device MAC address, IP address, connection times, data volume, and destination domains/IPs
> - Content filtering and threat inspection (TLS inspection not performed on guest traffic)
> - Sharing of security-relevant logs with law enforcement if required
> - Immediate disconnection if your device exhibits malicious behavior (scanning, malware C2, excessive bandwidth)
>
> **Contact:** IT Security — it-security@ivycollegiate.org  
> **Sponsor:** ___________________________ (ICA staff name & extension)

---

## Section G: Implementation Checklist (for IT)

| Item | Status (✓/✗/N/A) | Notes |
|------|------------------|-------|
| Guest VLAN created (VLAN ID: _____) | | |
| VLAN tagged on all APs + core switch | | |
| Firewall policy: Guest VLAN → Internet ONLY | | |
| Firewall policy: Guest VLAN → DENY all internal VLANs | | |
| Captive portal configured (auth method: __________) | | |
| Sponsor workflow documented (how staff vouches for guests) | | |
| Bandwidth shaping policy applied | | |
| Content filtering profile assigned | | |
| Client isolation enabled on all guest SSIDs | | |
| Syslog forwarding to SIEM configured | | |
| Retention policy set (90 days) | | |
| Acceptable use page branded + translated (EN/ZH) | | |
| Tested: sponsor can register guest in <2 min | | |
| Tested: guest device isolated from other guests | | |
| Tested: internal VLANs unreachable from guest | | |
| Documentation stored in IT runbook (link: __________) | | |

---

## Section H: Taiwan Context & Compliance Check (Planning Only)

**Taiwan Context:** NCC requires log retention 1 yr (Telecom Mgmt Act Art 15-1). PDPA applies to guest email/phone (PDPA Art 8). Classroom exercise — verify with IT/legal before implementation.

---

## Section I: Peer-Review Rubric (U3 L12)

| Criterion | ✓ / ✗ | Evidence / Notes |
|-----------|-------|------------------|
| Categories distinct & sponsor-based | | |
| Auth method matches risk level | | |
| Guest VLAN isolated from STAFF/SERVERS/IOT | | |
| AUP is student-readable (EN + ZH) | | |
| Logging fields + retention specified | | |
| Checklist implementable on ICA gear | | |

---

## Section J: Review & Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Policy Author** (student) | | | |
| **Peer Reviewer** (student) | | | |
| **IT Director** (teacher) | | | |
| **Next Review Due** | — | — | **6 months** |

## Homework (due 11:59 PM)

1. **Complete Sections A–I** with your group's decisions.
2. **Write one paragraph:** "If a guest's device is detected beaconing to a known C2 domain, what happens step-by-step? Who is notified, and within what timeframe?"
3. **Vocab:** Add to flashcards: `captive portal`, `client isolation`, `WPA3-SAE`, `EAP-TLS`, `MAB`, `DPI`, `acceptable use policy`, `sponsor-based access`, `risk appetite`, `residual risk`.

---

## Teacher Key — Common Gaps to Catch in Peer Review (U3 L12)

| Gap | Why It Matters | Fix |
|-----|----------------|-----|
| No sponsor workflow | Anyone can walk in and get access | Require ICA staff to pre-register guest in portal |
| "Internet only" not enforced by firewall | Guest VLAN can reach staff VLAN | Explicit DENY rule for all RFC1918 except DNS/DHCP |
| No client isolation | Guest-to-guest attacks (ARP spoof, malware spread) | Enable AP isolation on guest SSID |
| Bandwidth cap missing | One guest saturates link for everyone | 10/5 Mbps per device via QoS |
| Session logging not to SIEM | No detection of malicious guest behavior | Syslog → SIEM, correlation rules for C2, scanning |
| No content filtering | Malware, phishing, legal liability | DNS filtering (Cisco Umbrella, NextDNS, or local) |
| Time limits not enforced | Guests stay connected for weeks | RADIUS session-timeout + idle-timeout |
| Acceptable use not translated | Non-English visitors can't read it | EN + ZH (Traditional) minimum |
| No vendor/contractor distinction | Vendors need longer sessions, different access | Separate VLAN or stricter firewall for vendor MACs |
| "No VPN" not enforced | Guest bypasses content filter via corporate VPN | DPI block on OpenVPN/WireGuard/IPSec ports |

---

## Taiwan Context Note (for teacher)

- **NCC regulations** require public Wi-Fi providers to retain connection logs (MAC, time, duration) for **1 year**.
- **Personal Data Protection Act (PDPA)** — guest email/phone collected at captive portal = personal data. Must have consent checkbox + retention policy.
- **Traditional Chinese** mandatory for any public-facing captive portal in Taiwan.
- **Common attack in Taiwan:** Fake "iTaiwan" / "7-Eleven WiFi" / "FamilyMart WiFi" evil twins harvesting SMS OTPs. Guest policy must warn: "ICA Guest Wi-Fi SSID is **exactly** `ICA-Guest` — any other SSID is fake."