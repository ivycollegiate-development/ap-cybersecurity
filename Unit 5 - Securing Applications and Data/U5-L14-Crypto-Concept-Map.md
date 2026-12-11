# U5 L14: Crypto Concept Map — Symmetric vs Asymmetric (PAPER DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — SAST versus DAST, what input validation does not fix, where code review sits in the lifecycle.

**Learning Objectives:**
- CED Topic 5.3/5.4 · Skill 2.A — Compare symmetric and asymmetric cryptography without confusing their use cases
- CED Topic 5.4 · Skill 1.B — Place hashing, encryption, and signing correctly in a diagram
- CED Topic 5.3 · Skill 1.C — Classify a real system as using crypto correctly or merely appearing to

**Materials:** Notecards; `Worksheets/U5-L14-Crypto-Concept-Map-Binance-Supplement.md`; the TLS whiteboard frame; the "Crypto or not?" game cards.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Notecard drill (10 min):** Twelve terms, one per card — symmetric, asymmetric, hash, salt, IV, key exchange, signature, certificate, AEAD, key derivation, entropy, nonce. Sort into "same key both ways", "key pair", "one way, no key". Three piles, argued, then corrected.

3. **TLS whiteboard (14 min):** One diagram, drawn by the class, no slides: TCP, certificate exchange, key exchange, session key, encrypted application data. Every arrow gets a label and a question — where is the asymmetric part, where does it stop, why does the bulk traffic never touch an RSA key.

4. **Crypto in the wild — Binance supplement (10 min):** Worksheet supplement, on-chain transaction analysis: a stablecoin freeze, a mixer, a loan position, and the classification of assets into freezable and unfreezable. The crypto question is not "was it encrypted" but "who can reverse this, and under what authority".

5. **"Crypto or not?" game (7 min):** Six claims — a password hashed in a database, a VPN tunnel, a hashed file for integrity only, base64 encoding passed off as encryption, a signed driver, a QR code. Classify, defend, and catch the two that are not cryptography at all.

6. **Exit ticket (4 min):** "The single most common mistake you now expect people to make about encryption."

**Homework (due 11:59 PM — lab repo ready for U5 L15):** Finish the supplement. Bring the six OpenSSL commands written out.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Concept map and supplement marked for classification accuracy.
- **Base64-as-encryption is the trap to plant deliberately.** Students who laugh at it now will spot it on the exam.
- **The whiteboard is student-drawn.** A teacher-drawn TLS diagram is prettier and teaches less; keep hands on the marker.
