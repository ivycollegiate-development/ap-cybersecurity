# U5 L20: LAB — PKI Simulation (GITHUB LAB)

**⚡ No HW quiz.** Lab day.

**Learning Objectives:**
- CED Topic 5.4 · Skill 2.D — Create and verify a certificate chain: root, intermediate, leaf
- CED Topic 5.4 · Skill 1.D — Break the chain deliberately and interpret the resulting error
- CED Topic 5.4 · Skill 3.D — Record the chain and the verification output as evidence

**Materials:** VPS terminal, cloned `apcyber-u5-pki-simulation-lab`, the command sheet from U5 L17, `openssl` available, evidence folder.

---

## Activities

1. **Setup (5 min):** Repo cloned, terminal open. The four steps on the board: build root, build intermediate, build leaf, verify. Everything today is offline and local — no real trust store is touched.

2. **Build the chain (20 min):** Generate the root key and self-signed certificate; generate the intermediate and sign it with the root; generate the leaf and sign it with the intermediate. Then `openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem`. First-try success is rare; the debugging is the lesson.

3. **Break it on purpose (12 min):** Three deliberate failures — verify without the intermediate, verify with the leaf expired, verify a leaf issued for a different hostname. Record each error message verbatim. Error text is the most useful thing in the evidence file.

4. **Compromised-CA scenario (8 min):** Revoke the intermediate and re-verify. Then the discussion from U5 L17 made concrete: what a client needs in order to notice, and what happens to everything issued under that intermediate.

5. **Exit ticket (5 min):** "The error message you would expect if the client did not trust the root, and how it differs from the missing-intermediate error."

**Homework (due 11:59 PM — lab repo committed before U5 L21):** Commit chain files and the three verification transcripts.

---

## Assessment Notes

- **Graded:** repo — chain built correctly, three failures recorded with verbatim errors, revocation step complete.
- **Do not accept a working chain as the whole mark.** The graded skill is interpreting the failure modes; a student who never broke it has only done half the lab.
- **Offline only.** Nothing in this lab touches the machine's real trust store; state that before anyone runs a command as root.
