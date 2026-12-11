# U5 L08: Asymmetric Cryptography — RSA, ECC, PKI (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — symmetric key distribution problem, ECB pattern leakage, what a salt is for.

**Learning Objectives:**
- CED Topic 5.4 · Skill 2.A — Explain public-key cryptography and what it solves that symmetric cannot
- CED Topic 5.4 · Skill 1.B — Compare RSA and ECC, including key-size equivalence
- CED Topic 5.4 · Skill 1.C — Explain key exchange and why the private key never crosses the wire

**Materials:** Slides; Diffie-Hellman paint-mixing walkthrough (four colours, paper cups or whiteboard); RSA-versus-ECC key-size table; guided-notes handout.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook (5 min):** Two people who have never met need a shared secret, on a channel where everything is overheard. Symmetric encryption has an unsolved problem here — name it before naming the answer.

3. **Direct instruction (15 min):** Public key encrypts, private key decrypts; the reverse direction is signing (previewed, taught properly at U5 L11). RSA on prime factorisation, ECC on the discrete log over a curve, and the honest statement that ECC gets equivalent security from far smaller keys. Key exchange: Diffie-Hellman produces a shared secret without transmitting it.

4. **Activity — paint mixing (13 min):** The colour analogy, run with four colours. Alice and Bob each pick a private colour, exchange the mixed result, and arrive at the same final mixture. Then the attack step: Eve has both public mixtures and cannot separate them back into the private colours. Do it with actual cups if the room allows; the physical version is remembered.

5. **Activity — key-size comparison (8 min):** RSA-2048 against ECC-256 at equivalent strength. Three questions: why ECC scales down, which a phone prefers, and which is more exposed to a future quantum attack. The last one has no comfortable answer — say so.

6. **Exit ticket (4 min):** "The problem asymmetric cryptography solves, and the reason it does not replace symmetric encryption for bulk data."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L09):** Complete the key-size table and the two comparison questions on the notes sheet.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. Paint-mixing walkthrough recorded as participation.
- **The performance answer is the FRQ answer.** Asymmetric is used for key exchange and signatures, not for bulk encryption, because it is orders of magnitude slower — students who miss this write weak answers on every 5.4 prompt.
- **Do not teach signatures as "encrypting with the private key" and stop there.** That shorthand causes the confusion that U5 L11 has to fix.
