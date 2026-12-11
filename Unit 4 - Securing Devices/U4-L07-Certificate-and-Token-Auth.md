# U4 L7: 4.2 Authentication — Certificate-Based and Token-Based Auth (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ on password storage and MFA bypass from U4 L4 — salt versus pepper, what breaks a rainbow table, which MFA factor SMS is.

**Learning Objectives:**
- 4.2.A Explain authentication factors — place certificates and tokens in the possession category and say why they beat a shared secret
- 4.2.B Analyze password-based authentication vulnerabilities by contrast — what a certificate does that a password cannot
- 4.2.C Analyze token-based authentication vulnerabilities — algorithm confusion, missing signature verification, long-lived or unrevoked tokens

**Materials:** Slides, guided notes handout, `References/U4-Vocabulary-Reference.md` (token and PKI rows), whiteboard. Optional extension repo: `apcyber-u4-pki-cert-mgmt-lab` (built, unused on the calendar).

---

## Activities

1. **Quiz (5 min):** Collect, do not review yet.

2. **Hook (5 min):** Two doors. One opens to a password you were told, the other to a key cut for you alone. Ask which one an attacker who has read the company wiki can open. Land: **a secret that everyone can be told is not a secret.** This is the pivot from 4.2.2 to 4.2.3.

3. **Direct instruction — certificates and the chain of trust (14 min):**
   - A certificate binds a public key to an identity, signed by a CA. The trust is in the *chain*, not in the certificate.
   - **Root → intermediate → leaf.** A device trusts roots in a store, often hundreds of them, many operated by organisations it has no relationship with.
   - **Revocation** — CRL versus OCSP, and the practical failure: a revoked certificate still works offline because the check was skipped or soft-failed.
   - **Pinning** — the client refuses any key but the expected one; strong against a compromised CA, brutal to rotate.
   - Say the sentence students forget under pressure: **a certificate proves possession of a key, not the trustworthiness of the holder.**

4. **Direct instruction — tokens (12 min):** Session cookie versus bearer token versus JWT. A JWT is *signed*, not encrypted — anyone holding it can read the claims, so putting a role in a claim means trusting the signature and nothing else. Cover: `alg: none`, algorithm confusion (the U4 L6 lab), missing signature verification, no expiry, no revocation list, tokens replayed from logs.
   - OAuth 2.0 and OIDC in one line each: OAuth delegates **authorisation**, OIDC adds **identity**. Neither is authentication by itself; the token is the credential.

5. **Activity — hash, sign, encrypt (8 min):** Three-column board. Students place six items: password storage, TLS certificate, JWT integrity, BitLocker volume, file checksum, code signing. Correct placement is the only thing assessed here — the three words are routinely swapped in FRQ answers.

6. **Exit ticket (6 min):** "A token-based system with no expiry and no revocation list. Name the vulnerability, the attack it enables, and the one control that closes it." Collect.

**Homework (due 11:59 PM — pre-lab sheet at the start of U4 L8):** Read the printed U4 L8 pre-lab sheet. Do not answer it. Read CED 4.3 and note the nine TSMC baseline misconfigurations you do not yet recognise — they are the agenda for U4 L8 and the lab in U4 L11.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Exit ticket scored for naming the vulnerability class, not for the fix alone.
- **Common errors:** "JWT is encrypted"; "the CA guarantees the site is safe"; "OAuth is a login protocol".
- **Pacing:** the revocation block is the one to compress. Do not compress the signed-versus-encrypted distinction — it recurs in the FRQ on U4 L10.
- **Decision open:** `apcyber-u4-pki-cert-mgmt-lab` fits this period as an extension if the class finishes early; it is not on the calendar.
