# AP Cybersecurity — Unit 4 Practice Test: ANSWER KEY

**For U4 L16.** 20 items, 1 point each. Use the topic tally, not the total, as the diagnostic.

**Key:** `A D B C D  B A D C B  D C A B D  C A D B C`

---

| # | Ans | CED | Concept tested | One-line rationale |
|---|---|---|---|---|
| 1 | A | 4.1 | Unused services enlarge the surface | A listening service is exposure whether or not anyone connects |
| 2 | D | 4.1 | Act on exposure and exploitability, not score alone | A score ranks severity; your configuration decides urgency |
| 3 | B | 4.1/4.3 | End-of-life leaves no fix path | Segmentation and monitoring reduce exposure; they do not close the flaw |
| 4 | C | 4.1 | Default credential = misconfiguration | The software works as designed; the deployment exposes it |
| 5 | D | 4.3 | Pre-boot PIN supplies the missing user secret | TPM-only sealing releases the key to any boot of that machine |
| 6 | B | 4.2 | Salt defeats identical-hash grouping | One crack no longer exposes every matching account |
| 7 | A | 4.2 | Pepper lives outside the database | A stolen database must not contain the secret that strengthens every hash |
| 8 | D | 4.2 | Spraying signature: many accounts, few attempts | Low-and-slow avoids per-account lockout, so the pattern is breadth, not depth |
| 9 | C | 4.2 | Push bombing defeats approval fatigue | Number matching or a phishing-resistant factor removes the decision |
| 10 | B | 4.2 | Origin binding defeats lookalike domains | The credential cannot be asserted for a domain it was not registered to |
| 11 | D | 4.2 | Algorithm confusion: client-chosen `alg` | The verifier must pin the expected algorithm |
| 12 | C | 4.2 | Time step versus counter | Both are possession factors; neither resists real-time relay |
| 13 | A | 4.2 | Tuning for convenience raises false rejections | Threshold movement trades FAR against FRR |
| 14 | B | 4.3 | Patch performance = time to deploy | Release counts say nothing about your estate |
| 15 | D | 4.3 | Least privilege for service accounts | Rights are granted for a function, not accumulated from a one-off need |
| 16 | C | 4.3 | Allowlist denies unknown by default | Default-deny is the stronger position and requires an inventory |
| 17 | A | 4.3 | EDR telemetry richness | Process lineage, command lines, and host events reconstruct the timeline |
| 18 | D | 4.3 | File integrity needs a recorded baseline | The alert is only meaningful because the approved state was captured |
| 19 | B | 4.3 | Investigate the successful session, not the failures | The failures are noise; the success is the event that matters |
| 20 | C | 4.3 | Tune for actioned alerts | Context plus threshold converts volume into signal |

---

## Topic tally (fill in during the sprint)

| Unit 4 topic | Items | Your misses | Action |
|---|---|---|---|
| 4.1 Device vulnerabilities | 1, 2, 3, 4 |  |  |
| 4.2 Authentication | 6, 7, 8, 9, 10, 11, 12, 13 |  |  |
| 4.3 Protecting devices | 5, 14, 15, 16, 17, 18, 19, 20 |  |  |

**Reading the tally.** Three or more misses inside one topic means that topic is not secure, whatever the total. Fewer than two misses in every topic with a total under 14/20 means the material is there and the pacing is not — the fix is practice at speed, not re-teaching.
