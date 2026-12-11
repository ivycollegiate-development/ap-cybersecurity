# U5 L11: Digital Signatures and Certificates (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — what a public key encrypts, why ECC keys are smaller, what the access control lab's violation check proved.

**Learning Objectives:**
- CED Topic 5.4 · Skill 2.A — Explain how a digital signature provides authenticity and integrity
- CED Topic 5.4 · Skill 2.C — Trace a certificate chain from root to server
- CED Topic 5.4 · Skill 1.D — Explain what revocation is for and why expiry alone is not enough

**Materials:** Slides; three printed certificate chains (a bank, a small site, one expired); browser DevTools on a projector; certificate-inspection sheet.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook (5 min):** "You type a bank's address. How does the browser know it is talking to the bank and not to a laptop in a café?" Take answers, then point out the one nobody gives: the browser trusts a list it was shipped with.

3. **Direct instruction — signatures (13 min):** Hash the document, sign the hash with the private key, verify with the public key, compare. Two properties fall out: integrity (any change breaks the hash) and authenticity (only the private key holder could have produced it). Non-repudiation, stated carefully. Then correct the shorthand from U5 L08 — signing is not encryption run backwards, even though the same key pair is involved.

4. **Direct instruction — PKI (12 min):** CA, intermediate, end certificate; root store on the device. X.509 fields that matter: subject, issuer, validity, public key, signature algorithm. Revocation: CRL and OCSP, and the honest limitation that revocation only works if the client checks.

5. **Activity — certificate inspection (8 min):** Three sites in DevTools → Security. Record issuer, validity, key algorithm, signature algorithm. The expired or self-signed one is the interesting case: what the browser does, and why the warning is deliberately hard to dismiss.

6. **Exit ticket (7 min):** "A software update signed by the vendor arrives. Walk the verification in four steps, naming what breaks if one byte changed."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L12):** Finish the inspection sheet. Identify one certificate in the chain that is not the server's own, and say what it is for.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Inspection sheet checked for the four fields per site.
- **The chain is the item students fail.** If they think the root CA signs the server certificate directly, PKI questions will beat them every time.
- **Keep the quantum question short.** It is real but not on this test; a two-sentence honest answer is enough.
