# U4 L10 Worksheet — FRQ Walk-Through: Stolen Laptop Scenario

**Name:** ________________________  **Period:** ___  **Date:** Jan 14, 2027

---

## Scenario

**Dr. Chen** (TSMC Fab 18A process engineer) leaves her laptop in a taxi in Hsinchu. The laptop contains:
- SSH keys for fab controller access (`~/.ssh/id_ed25519`, no passphrase)
- VPN config for TSMC internal network
- Local copies of process recipes (PDF, not encrypted)
- Browser session with active TSMC SSO cookies

The laptop has: **Windows 11 Pro, BitLocker enabled (TPM-only), no PIN, standard user (not admin), MDM enrolled but remote wipe not configured.**

---

## FRQ Prompt (25 minutes)

**Answer all parts. Write in complete sentences. Use CED terminology.**

### (a) Identify **three** security controls that were **missing or misconfigured** on this laptop that increased the impact of the theft. For each, name the CED topic (4.x) and explain the risk. (6 pts)

1. ____________________________________________________________________________
   CED Topic: ____  Risk: _________________________________________________________

2. ____________________________________________________________________________
   CED Topic: ____  Risk: _________________________________________________________

3. ____________________________________________________________________________
   CED Topic: ____  Risk: _________________________________________________________

---

### (b) The laptop uses **BitLocker with TPM-only** (no PIN, no USB key). Explain **two** attack vectors that could bypass this encryption and access the data. Reference specific techniques. (4 pts)

1. ____________________________________________________________________________
   Technique: ____________________________________________________________________

2. ____________________________________________________________________________
   Technique: ____________________________________________________________________

---

### (c) The SSH key `id_ed25519` has **no passphrase**. Describe the **immediate** and **long-term** actions TSMC security should take. Include MITRE ATT&CK techniques for the adversary's likely next steps. (6 pts)

**Immediate (0-1 hour):**
______________________________________________________________________________
______________________________________________________________________________
MITRE: ______________________________________________________________________

**Long-term (24+ hours):**
______________________________________________________________________________
______________________________________________________________________________
MITRE: ______________________________________________________________________

---

### (d) The laptop was **MDM-enrolled** but **remote wipe was not configured**. Explain the difference between **device wipe** and **selective wipe**. Which would be appropriate here and why? (4 pts)

**Device wipe:** _________________________________________________________________
______________________________________________________________________________

**Selective wipe:** _______________________________________________________________
______________________________________________________________________________

**Appropriate choice:** _________________________________________________________
**Justification:** _______________________________________________________________

---

### (e) Propose **three** hardening changes to the laptop baseline policy that would reduce impact of future thefts. Each must map to a different CED 4.3 sub-topic. (5 pts)

| Change | CED 4.3 Sub-topic | MITRE Mitigation |
|--------|-------------------|------------------|
| 1. | | |
| 2. | | |
| 3. | | |

---

## Peer Review Checklist (exchange with partner)

- [ ] All 5 parts answered
- [ ] CED topic numbers correct (4.1, 4.2, 4.3, 4.4)
- [ ] MITRE technique IDs valid (format Txxxx.xxx)
- [ ] Complete sentences used
- [ ] Technical terms used correctly (BitLocker, TPM, SSH, MDM, remote wipe)

**Reviewer:** ________________________  **Score:** ____ / 25