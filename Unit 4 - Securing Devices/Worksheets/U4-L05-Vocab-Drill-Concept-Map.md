# U4 L5 Worksheet — Vocabulary Drill + Concept Map (Topics 4.1-4.2)

**Name:** ________________________  **Period:** ___  **Date:** Jan 7, 2027

---

## Part 1: Vocabulary Drill (20 pts — 1 pt each)

Match each term to its definition. Write the letter in the blank.

| Term | Definition |
|------|------------|
| ___ 1. Attack surface | A. Authentication using something you have (e.g., TOTP, hardware key) |
| ___ 2. Least privilege | B. Reducing the number of entry points an attacker can target |
| ___ 3. Salt (passwords) | C. Random data added before hashing to defeat rainbow tables |
| ___ 4. Rainbow table | D. Precomputed hash → plaintext lookup table |
| ___ 5. Timing attack | E. Inferring secrets from variations in execution time |
| ___ 6. Multi-factor auth (MFA) | F. Using 2+ factors from different categories (know/have/are) |
| ___ 7. JWT (JSON Web Token) | G. Compact, URL-safe token with header.payload.signature |
| ___ 8. Algorithm confusion | H. Verifier accepts a different algorithm than intended (e.g., HS256 vs RS256) |
| ___ 9. TOTP | I. Time-based One-Time Password (RFC 6238), typically 30s window |
| ___ 10. Shared secret | J. Symmetric key known to both prover and verifier |
| ___ 11. Replay attack | K. Capturing and re-sending a valid authentication message |
| ___ 12. PTY scope / ptrace_scope | L. Kernel setting controlling process tracing (0=allow, 1=restrict) |
| ___ 13. Auditd | M. Linux audit daemon — logs security-relevant events |
| ___ 14. Unattended-upgrades | N. Automatic installation of security patches |
| ___ 15. Attack surface reduction | O. Disabling/removing unnecessary services, ports, accounts |
| ___ 16. Least privilege (config) | P. Accounts/services run with minimum necessary permissions |
| ___ 17. Secure baseline | Q. Documented, hardened configuration applied consistently |
| ___ 18. Idempotency | R. Operation produces same result whether run once or many times |
| ___ 19. FIM (File Integrity Monitoring) | S. Detecting unauthorized changes to critical files |
| ___ 20. MITRE ATT&CK | T. Knowledge base of adversary tactics, techniques, procedures |

---

## Part 2: Concept Map (15 pts)

Draw connections between the concepts. Use arrows with labels.

```
                    [Authentication]
                          |
        -----------------------------------------
        |                   |                   |
   [Knowledge]         [Possession]          [Inherence]
  (Password)          (Token/TOTP)           (Biometric)
        |                   |                   |
        v                   v                   v
   [Unsalted          [Algorithm           [False
    Hash +             Confusion]           Acceptance
    Timing]                                  Rate]
        |                   |
        +--------+----------+
                 |
            [MFA Bypass]
                 |
        -------------------------
        |           |           |
   [Wide          [Secret      [Replay
    Window]       Reuse]       Cache Fail]
```

**Add 3 more connections with labels:**

1. ________________________________________ → ________________________________________
2. ________________________________________ → ________________________________________
3. ________________________________________ → ________________________________________

---

## Part 3: CED Standard Mapping (5 pts)

Match each CED standard to the vocabulary term it primarily assesses.

| CED Standard | Term (from Part 1) |
|--------------|-------------------|
| 4.1.A — Explain device vulnerabilities | |
| 4.1.B — Analyze attack surfaces | |
| 4.2.A — Explain authentication factors | |
| 4.2.B — Analyze password vulnerabilities | |
| 4.2.C — Analyze token vulnerabilities | |

---

## Part 4: Quick Definitions (5 pts)

Define in one sentence each:

**Attack surface reduction:** _____________________________________________________________

**Least privilege:** _____________________________________________________________________

**Idempotency (infrastructure):** _______________________________________________________

**FIM:** _______________________________________________________________________________

**MITRE ATT&CK technique ID format:** __________________________________________________