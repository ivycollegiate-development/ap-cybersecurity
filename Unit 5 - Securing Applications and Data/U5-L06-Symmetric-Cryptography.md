# U5 L06: Symmetric Cryptography — AES, DES, Key Management (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — which Juice Shop challenge tested stored XSS, what the fix for a UNION injection is, what "in scope" meant for the lab.

**Learning Objectives:**
- CED Topic 5.3 · Skill 2.A — Explain symmetric encryption and the role of key length
- CED Topic 5.3 · Skill 1.B — Compare stream and block ciphers, and ECB against CBC and GCM
- CED Topic 5.3 · Skill 1.D — Explain why key generation quality is a security property, not an implementation detail

**Materials:** Slides; Cold Card video (5:10, stop before the sponsor segment); `Cold-Card-Case-Study-Worksheet.md` (class set); ECB-versus-CBC image pair projected; cipher-wheel handout.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook — Cold Card (6 min):** Play the video. "Roughly 1,600 BTC taken from a hardware wallet, no malware, no phishing. The bug was the random number generator." Stop and ask: if the encryption was never broken, how did the wallet get drained?

3. **Direct instruction (15 min):** One key both directions. Stream ciphers (RC4, ChaCha20) versus block ciphers (AES, DES/3DES). Modes and what each gets wrong: ECB leaks pattern, CBC needs a random IV, GCM adds authentication. Key length: AES-128 against AES-256, and why doubling the key is not doubling the work in the way students expect.

4. **Activity — ECB versus CBC images (8 min):** Same bitmap, two modes. ECB shows the silhouette. Ask what that means for a database column or a file store, then name the real-world analogue — pattern leakage without decryption is still a leak.

5. **Activity — Cold Card worksheet (11 min):** Vocabulary (hardware wallet, seed phrase, entropy, TRNG/PRNG, mempool) plus the comprehension set. The item that matters: patching the firmware cannot fix keys generated on broken randomness, so the only remedy is generating new keys and moving funds. That distinction — fix the code versus migrate the keys — is the exit skill of the period.

6. **Exit ticket (5 min):** "One weakness of symmetric encryption, and how key length does or does not help."

**Homework (due 11:59 PM — 3 MCQ at the start of U5 L07):** Finish the Cold Card worksheet. Write three sentences on why entropy is a security control.

---

## Assessment Notes

- **Graded:** 3-MCQ quiz, 8 pts. Cold Card worksheet marked for the vocabulary and the migration question.
- **Do not let the video run past the sponsor read.** Cue it, not play-and-hope.
- **The RNG point is the transferable one.** It returns in U5 L12 (Enigma) and U5 L15 (OpenSSL salt); flag it forward now so students see the through-line.
