# U4 L07 Quiz — Certificate and Token Auth

**3 multiple-choice questions · 5 minutes · closed notes.** On password storage and MFA bypass from U4 L04.

**Name:** ____________________________  **Score:** ______ / 3

---

**1.** A system salts each password with a per-user random value and hashes with Argon2id. An attacker steals the database. Which statement is correct?

A. The passwords are recoverable instantly because the salt is stored alongside the hash
B. The pepper is now public, so the hashes fall immediately
C. The hashes cannot be attacked at all
D. The salt stops precomputed tables and stops identical passwords from colliding, but the attacker can still test guesses per user — the slow hash is what makes that expensive

**2.** A JWT is signed with RS256. An attacker changes the header to `alg: none`, removes the signature, and the server accepts the token. What failed?

A. The signature algorithm was too weak
B. The server trusted the algorithm named by the token instead of pinning the one it issued — so the attacker chose the verification method
C. The token expired
D. The key pair was compromised

**3.** Which statement about a TOTP code that is valid for 30 seconds is correct?

A. It cannot be reused at all
B. It is phishing-resistant because it expires
C. It can be replayed within its window unless the server records used codes, and a wide drift tolerance enlarges that window
D. It is a biometric factor

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | D | Salt defeats precomputation, not per-user guessing; the work factor is the second half of the defence |
| 2 | B | Algorithm confusion: the verifier must pin `alg` |
| 3 | C | Replay within window plus widened drift is the two-part risk |

**Item notes.** These three items are the spine of the certificate-and-token period. Item 2 is the one that appears on the unit test in a different guise.
