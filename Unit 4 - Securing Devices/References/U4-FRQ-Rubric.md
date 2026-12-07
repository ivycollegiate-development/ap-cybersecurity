# U4 FRQ Rubric — Unit 4 Free-Response Questions

**AP Cybersecurity — Unit 4: Securing Devices**
**For Teacher Use Only — Grading Reference**

---

## General Scoring Principles

- **Points are earned, not deducted** — no penalty for incorrect statements unless they contradict a correct point.
- **CED terminology required** — students must use terms from the Course Exam Description (attack surface, least privilege, MFA factors, MITRE IDs, etc.).
- **MITRE ATT&CK IDs** must be valid format (Txxxx.xxx). Technique name alone = partial credit.
- **Complete sentences** required for full credit. Bullet points accepted if complete thoughts.
- **Partial credit** for partially correct answers — see breakdowns below.

---

## FRQ: Stolen Laptop Scenario (U4 L10) — 25 pts

### (a) Three missing/misconfigured controls (6 pts — 2 pts each)

| Control | CED Topic | Risk (1 pt) | Correct CED Topic (1 pt) |
|---------|-----------|-------------|--------------------------|
| SSH key **no passphrase** | 4.2.B / 4.2.D | Private key = full access to fab controllers if laptop compromised | 4.2.B (password/credential protection) or 4.2.D (MFA/possession factor) |
| BitLocker **TPM-only (no PIN)** | 4.3.A / 4.3.C | Cold boot / DMA / TPM sniffing attacks can extract keys; no pre-boot auth | 4.3.A (hardening) or 4.3.C (encryption/config) |
| **Remote wipe not configured** (MDM enrolled) | 4.3.C / 4.4.A | Cannot remotely erase data; device remains accessible until battery dies | 4.3.C (device management) or 4.4.A (incident response) |
| *Also acceptable:* Standard user but SSH keys in profile; active SSO cookies; no auto-lock timeout; no device encryption for process recipe PDFs | | | |

**Scoring:** 1 pt for control, 1 pt for correct CED topic + risk explanation. Max 6 pts.

---

### (b) Two BitLocker TPM-only bypass vectors (4 pts — 2 pts each)

| Attack Vector | MITRE Technique | Explanation (1 pt each) |
|---------------|-----------------|--------------------------|
| **Cold boot attack** | T1003.001 (OS Credential Dumping: LSASS Memory) or T1556.002 (Password Filter) | DRAM remanence allows key extraction after power loss; TPM-only releases key early in boot |
| **DMA attack (Thunderbolt/PCIe)** | T1003.001 / T1556.002 | Malicious device reads RAM via DMA before OS locks memory; TPM doesn't protect against this |
| **TPM sniffing (interposer)** | T1200 (Hardware Additions) / T1556.002 | Hardware interposer on SPI bus captures key as TPM releases it |
| **Evil maid / bootloader modification** | T1542.003 (Pre-OS Boot: Bootkit) | Modify unencrypted boot partition to log keystrokes / capture key |
| **Windows Sleep/Hibernate (not shutdown)** | T1003.001 | Keys remain in RAM; `manage-bde -protectors -disable` not enforced |

**Scoring:** 1 pt for valid vector, 1 pt for correct MITRE ID. Max 4 pts.

---

### (c) SSH key no passphrase — immediate & long-term actions (6 pts)

**Immediate (0-1 hour) — 3 pts:**
| Action | MITRE (1 pt) | Explanation (1 pt) |
|--------|--------------|-------------------|
| Revoke/rotate **all** SSH keys from that laptop | T1556.002 / T1550.002 | Prevent lateral movement to fab controllers |
| Force password reset for Dr. Chen's accounts | T1556.002 | Credential rotation |
| Check auth logs for anomalous SSH from laptop IP / Dr. Chen's account | T1021.004 / T1069.002 | Detect lateral movement |

**Long-term (24+ hours) — 3 pts:**
| Action | MITRE (1 pt) | Explanation (1 pt) |
|--------|--------------|-------------------|
| Enforce **passphrase on all SSH keys** (policy + technical enforcement) | T1556.002 mitigation | Defense in depth |
| Deploy **SSH certificate authority** (short-lived certs) instead of static keys | T1550.002 mitigation | Eliminates long-lived key risk |
| Configure **MDM remote wipe** + test quarterly | T1529 (System Shutdown/Reboot) mitigation | Incident response readiness |
| Implement **hardware security keys** (FIDO2) for SSH (OpenSSH 8.2+ supports sk-keys) | T1556.002 mitigation | Possession factor bound to hardware |

**Scoring:** 1 pt per action (max 3 immediate, 3 long-term), 1 pt per correct MITRE. Must have at least 1 MITRE in each section for full credit.

---

### (d) Device wipe vs Selective wipe (4 pts)

| Aspect | Device Wipe (2 pts) | Selective Wipe (2 pts) |
|--------|---------------------|------------------------|
| **Definition** | Factory reset — erases **all** data, OS, user profiles, MDM enrollment | Removes **only** corporate data/apps/profiles; leaves personal data and OS intact |
| **Use case** | Device lost/stolen, employee separation, repurposing | BYOD, employee leaves but keeps device |
| **Appropriate here** | **Device wipe** — laptop stolen, contains sensitive fab data + SSH keys + VPN + SSO cookies. Selective wipe leaves OS/keys/cookies if not perfectly scoped. | Not appropriate — risk of residual data (SSH keys in profile, browser cookies, cached credentials) |

**Scoring:** 1 pt per correct definition, 1 pt per correct use case. 2 pts for correct choice + justification.

---

### (e) Three hardening changes (5 pts — ~1.67 each)

| Change | CED 4.3 Sub-topic (1 pt) | MITRE Mitigation (0.67 pt) |
|--------|--------------------------|----------------------------|
| Require **BitLocker PIN + TPM** (or startup key) | 4.3.C (logging/monitoring/config) | M1040 (Behavior Prevention on Endpoint) / M1022 (Restrict File Permissions) |
| Enforce **SSH key passphrase** + hardware-backed keys (FIDO2) | 4.2.B/D (auth) but maps to 4.3.A (hardening principle) | M1042 (Disable or Remove Feature or Program) / M1026 (Privileged Account Management) |
| Configure **MDM remote wipe** + auto-wipe after N failed unlocks | 4.3.C (monitoring/response) | M1029 (Remote Data Deletion) |
| Disable **sleep/hibernate** — require shutdown (keys not in RAM) | 4.3.A (attack surface reduction) | M1040 |
| **Encrypt process recipe PDFs** (EFS or container) | 4.3.C (data protection) | M1041 (Encrypt Sensitive Information) |
| **Auto-lock** after 5 min inactivity + require auth on wake | 4.3.A | M1026 |
| **Certificate-based VPN** (no password/cookie auth) | 4.2.C / 4.3.A | M1042 / M1026 |

**Scoring:** Each row = 1 pt for change, 0.5 pt for correct CED 4.3 sub-topic, 0.17 pt for MITRE mitigation. Must map to **different** 4.3 sub-topics (A, B, C, or D).

---

## Common FRQ Errors (Deduct / No Credit)

| Error | Penalty |
|-------|---------|
| Missing CED topic number | -0.5 per occurrence |
| Invalid MITRE ID format (not Txxxx.xxx) | -0.5 per occurrence |
| "MFA" without specifying factors | -1 (must name categories) |
| "Encryption" without specifying what/where | -1 (BitLocker ≠ file encryption) |
| Confusing device wipe / selective wipe | -2 on (d) |
| No MITRE ID in (b) or (c) | -1 per missing MITRE |
| Vague "update software" without mechanism | No credit for 4.3.D |

---

## Conversion to AP Score (25 pts)

| Raw Score | AP Equivalent | Descriptor |
|-----------|---------------|------------|
| 23-25 | 5 | Extremely well qualified |
| 20-22 | 4 | Well qualified |
| 16-19 | 3 | Qualified |
| 12-15 | 2 | Possibly qualified |
| <12 | 1 | No recommendation |

---

## Teacher Notes

- **Anchor papers:** Keep 1-2 exemplars at each score level for calibration.
- **Blind grading:** Grade all (a) first, then all (b), etc. — reduces halo effect.
- **MITRE reference:** Keep ATT&CK Enterprise matrix handy for ID verification.
- **Partial credit philosophy:** "A student who identifies the TPM-only risk but names wrong MITRE still gets 1/2 on that vector."