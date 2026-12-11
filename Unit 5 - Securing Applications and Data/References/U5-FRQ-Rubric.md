# Unit 5 FRQ Rubric — Application and Data Security

Use with `Unit 5 - Securing Applications and Data/U5-L19-FRQ-Walk-Through-E-Commerce-Breach.md` and the FRQ portion of the Unit 5 test. Four parts, 10 marks each, 40 total. Mark the criterion, not the prose.

## Universal criteria (apply to every part)

| Criterion | 2 marks | 1 mark | 0 marks |
|---|---|---|---|
| **Names the CED topic** | Names the topic (5.1–5.6) and the specific sub-concept | Names the topic only | No topic reference |
| **Uses scenario evidence** | Cites a detail from the prompt that supports the answer | Refers to the scenario generally | Generic answer, could fit any case |
| **Names the layer** | Identifies where the control sits (code, configuration, network, policy, process) | Vague location ("in the system") | No location given |

## Part (a) — Vulnerability identification

- Correctly classifies the vulnerability (SQLi, XSS, CSRF, traversal, deserialisation, weak crypto, misconfiguration) — 4 marks
- Quotes or paraphrases the evidence in the scenario that establishes it — 3 marks
- States what the attacker gains from it — 3 marks

**Common failures:** naming a technique instead of a class ("they used a payload"); classifying by symptom ("data was stolen") rather than by mechanism.

## Part (b) — Access control failure

- Names the model in use and the model that should have been in use — 4 marks
- Identifies the specific permission or role that was wrong, not just "poor access control" — 3 marks
- Applies least privilege or separation of duties by name, with the consequence — 3 marks

**Common failures:** describing a firewall as an access control model; recommending RBAC without saying which role changes.

## Part (c) — Cryptographic assessment

- States whether a cryptographic failure exists, and commits to the answer — 4 marks
- If yes: names the failure precisely (weak key generation, missing authentication, ECB mode, absent TLS verification) — 3 marks each way
- If no: explains what the scenario *does* show, so the absence is a finding rather than a gap — 3 marks

**This part is deliberately ambiguous.** A student who invents a cryptographic failure where none exists scores 0 on the first criterion, regardless of how well the invention is argued.

## Part (d) — Detection gap

- Names the log source or control that would have exposed the activity — 4 marks
- Describes the indicator specifically (status-code pattern, out-of-range source, volume deviation, time-of-day) — 3 marks
- Distinguishes prevention from detection, and says which was missing — 3 marks

**Common failures:** "they should have had a SIEM" — a product is not an indicator; conflating "would have stopped it" with "would have noticed it".

## Marking discipline

1. **Mark one criterion at a time across the whole set** before moving to the next. It halves the drift between the first and last paper.
2. **No half marks.** If an answer sits between two bands, take the lower one and write the missing element beside it.
3. **Write the absent sentence, not a number alone.** "No layer named" is feedback; a 6/10 is not.
4. **Record item-level misses.** The three most-missed criteria across the class become the re-teach for the next flex period.

## Totals

| Band | Marks | Reading |
|---|---|---|
| Strong | 34–40 | Answer would score on the AP exam without adjustment |
| Secure | 26–33 | Mechanism understood; evidence or layer missing |
| Developing | 16–25 | Correct vocabulary, wrong application |
| Weak | 0–15 | Generic answer, no scenario contact |
