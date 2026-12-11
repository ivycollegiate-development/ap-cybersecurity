# U5 L12: Pre-Lab — Symmetric Encryption Lab Prep (PAPER DAY)

**⚡ No HW quiz.** The worksheet is the assessment of readiness.

**Learning Objectives:**
- CED Topic 5.3 · Skill 1.B — Trace the shift from substitution ciphers to modern block ciphers
- CED Topic 5.3 · Skill 1.D — Explain key space, cribs, and why search alone is not cryptanalysis
- CED Topic 5.3 · Skill 3.D — Plan the OpenSSL tasks: what to encrypt, what to change, what to record

**Materials:** `Worksheets/U5-L12-Cracking-Enigma-Worksheet.md` (class set), the Enigma excerpt queued at 23:05, browser access to the MVUEH exhibit, OpenSSL command sheet for the lab.

---

## Activities

1. **Warm-up — Caesar to Enigma (8 min):** Fill section 1 together. A Caesar cipher has 25 usable keys; Enigma changed the substitution for every letter using rotating rotors and a plugboard; the machine design was public and the *key* was the secret. That last answer is the whole lesson in four words.

2. **Clip (7 min):** The 1941 message recovery, started at 23:05. Before playing, pose the question the worksheet asks: the recovered message was 82 characters — why is small harder, not easier? Answer afterwards: fewer characters means fewer constraints per candidate, and brute force cannot check 159 quintillion settings in any human timeframe.

3. **Exhibit — decode along (14 min):** Students work the MVUEH exhibit in the browser: recovered message, rotor order, ring settings, body start, then the header task at GTA/KCI. Everyone should see the same three letters light up; if someone does not, they have misread the panel, not found a bug.

4. **Cribs and evidence (10 min):** Section 3's harder questions. Why a guessed phrase shrinks the search ("ROSENOWROSENOW" as crib); why the header carried the message start but never the daily key (the modern analogue is a session key wrapped by a long-term key); and what it means that the two surviving ciphertext copies disagreed at eight positions — test the evidence, do not trust the search.

5. **Lab briefing (6 min):** The OpenSSL tasks for U5 L15, read aloud: create plaintext, encrypt with AES-256-CBC and a salt, decrypt, flip one bit and observe, compare against DES, then encrypt without a salt and look for the pattern. Predict now what the no-salt case will show.

6. **Exit ticket (5 min):** "The one thing about key management you now expect the lab to demonstrate."

**Homework (due 11:59 PM — command sheet ready for U5 L15):** Finish the worksheet through section 4, and write the six OpenSSL commands with a one-line note on what each flag does.

---

## Assessment Notes

- **Graded:** worksheet, completion and the free-response items. Command sheet checked before the lab.
- **Do not pre-teach the lab.** The prediction is the point; the surprises get resolved at U5 L15.
- **The Enigma material is deliberately historical.** It exists to make key space and cribs concrete before AES arrives; resist expanding it into a second cryptography lecture.
