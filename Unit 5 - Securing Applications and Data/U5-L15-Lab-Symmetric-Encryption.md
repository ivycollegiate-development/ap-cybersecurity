# U5 L15: LAB — Symmetric Encryption with OpenSSL (GITHUB LAB)

**⚡ No HW quiz.** Lab day.

**Learning Objectives:**
- CED Topic 5.3 · Skill 2.D — Encrypt and decrypt files with AES and observe mode effects
- CED Topic 5.3 · Skill 1.C — Explain the role of salt, IV, and key derivation
- CED Topic 5.3 · Skill 3.D — Record commands and outputs as reproducible evidence

**Materials:** VPS terminal or code-server, cloned `apcyber-u5-symmetric-encryption-lab`, the command sheet from U5 L12, the prediction they wrote.

---

## Activities

1. **Setup (5 min):** Repo cloned, terminal open, `evidence/` folder created. Recap the four flags that matter: `-aes-256-cbc`, `-salt`, `-pbkdf2`, `-in`/`-out`.

2. **Core tasks (20 min):** Write a plaintext file. Encrypt with AES-256-CBC and a salt. Decrypt and diff against the original. Then the observation that makes the period: flip one byte in the ciphertext and decrypt — what comes out, and does it fail cleanly? Almost nobody predicts the answer correctly.

3. **Comparison tasks (12 min):** Encrypt the same file with DES and compare output length; encrypt twice with no salt and compare the two ciphertexts — identical, which is exactly the leak salt prevents. Then the CBC-with-fixed-IV variant, which shows the same problem at block level.

4. **Prediction reckoning (5 min):** Read back the U5 L12 predictions. Which held, which did not, and what the miss reveals about the mental model.

5. **Discussion — key custody (4 min):** Lose the key and the data is gone; lose the plaintext and the ciphertext may as well be. Why does macOS use FileVault's AES-XTS rather than a basic CBC setup? Keep it to the architectural point: different threat, different construction.

6. **Exit ticket (4 min):** "What the salt does, and what it does not do."

**Homework (due 11:59 PM — lab repo committed before U5 L16):** Commit commands and outputs. Paste the byte-flip result into the evidence file with one sentence of interpretation.

---

## Assessment Notes

- **Graded:** repo — all seven tasks, evidence present, byte-flip explained.
- **Paste the commands, not just the results.** The graded skill is reproducibility; a screenshot of a terminal with no command history is not evidence.
- **The no-salt result is the memorable finding.** If a student leaves thinking "salt makes the password stronger" rather than "salt makes identical inputs produce different ciphertexts", correct it on the spot.
