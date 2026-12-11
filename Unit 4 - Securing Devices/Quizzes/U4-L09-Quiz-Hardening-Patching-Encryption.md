# U4 L09 Quiz — Into Hardening, Patching, Encryption

**4 multiple-choice questions · 5 minutes · closed notes.** On hashes, certificate-based authentication, and token vulnerabilities.

**Name:** ____________________________  **Score:** ______ / 4

---

**1.** Which property does a password hash need that a file-integrity hash does not?

A. It must be reversible by the server
B. It must be deliberately slow, because a human-chosen password has low entropy and offline guessing must be made expensive
C. It must be shorter than the password
D. It must be sent to the client

**2.** In certificate-based authentication, what does the client prove to the server?

A. That it knows the server's public key
B. That its certificate has not expired, which is the only check
C. That its password matches the certificate serial number
D. That it holds the private key corresponding to the public key in its certificate, by signing a challenge — the private key never crosses the network

**3.** A JWT is used as a session token. The server stores no session state and trusts any token whose signature verifies. Which risk is created, and what mitigates it?

A. A stolen token remains valid until it expires; mitigations are short lifetimes with refresh, revocation lists or key rotation, and binding the token to something the attacker does not have
B. None, because signatures are unforgeable
C. Tokens cannot be stolen over TLS
D. The signature key can be recovered from the token

**4.** Which statement about revocation is correct?

A. An expired certificate is effectively revoked, so expiry is sufficient
B. Revocation is automatic once the CA is notified
C. Revocation requires the client to check — CRL or OCSP — and a client that never checks will accept a revoked certificate until it expires
D. Only root certificates can be revoked

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | B | Low-entropy secrets demand a slow KDF; integrity hashes face no guesser |
| 2 | D | Proof of possession of the private key, not transmission of it |
| 3 | A | Stateless tokens make revocation the hard problem; lifetime is the lever |
| 4 | C | Revocation is a client-side check, and the check is optional in practice |

**Item notes.** Item 3 is the item to discuss aloud — students assume a signature implies revocability. Item 4 sets up the pinning discussion later in the period.
