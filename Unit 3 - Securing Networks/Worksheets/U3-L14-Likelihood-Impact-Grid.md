# Likelihood and Impact Grid — Unit 3

Network risk is two numbers, not one. **Likelihood** is how easily the weakness can be used here, by someone who wants in. **Impact** is what it costs when it works. A weakness that is easy and cheap is a nuisance; a weakness that is hard but catastrophic is still a project. Both get prioritised, but not first.

## The scales

| Score | Likelihood | Impact |
|---|---|---|
| 5 | Anyone on the network can do it with a tool they can download, no credentials | Safety, life, or the whole organisation stops |
| 4 | Requires inside knowledge or a captured credential, common skill | Regulated data disclosed, or a service down for days |
| 3 | Requires a specific condition to be present, moderate skill | One service degraded, recoverable in a day |
| 2 | Requires physical access or a chain of two failures | Localised disruption, limited data |
| 1 | Theoretical, no known working method here | Cosmetic or no measurable effect |

## The grid

Plot each scenario as a letter in one cell. Risk score = likelihood × impact.

| ___ | **Impact 1** | **Impact 2** | **Impact 3** | **Impact 4** | **Impact 5** |
|---|---|---|---|---|---|
| **Likelihood 5** | 5 | 10 | 15 | 20 | 25 |
| **Likelihood 4** | 4 | 8 | 12 | 16 | 20 |
| **Likelihood 3** | 3 | 6 | 9 | 12 | 15 |
| **Likelihood 2** | 2 | 4 | 6 | 8 | 10 |
| **Likelihood 1** | 1 | 2 | 3 | 4 | 5 |

Bands: 1–4 accept and monitor, 5–9 plan a fix, 10–16 fix this term, 17–25 fix before anything else.

## Scenarios to place

| # | Situation |
|---|---|
| A | A school runs one WPA2-PSK Wi-Fi network for staff, students and guests. The passphrase has not changed in four years and is printed on the reception desk card. |
| B | A clinic's billing server and its exam-room workstations sit on one flat network with no internal filtering. |
| C | A plant historian server runs a web interface with default credentials on the engineering VLAN. |
| D | A small business lets staff use the same local administrator password on every laptop so IT can fix them quickly. |
| E | A company's public website is on a shared host and has no WAF; its customer database is on a separate network behind a firewall. |
| F | A school's guest network is isolated from the staff network, has a captive portal, and allows outbound DNS only through the school resolver. |
| G | An office keeps a NAS with backups on the same VLAN as user machines, protected by a password shared in a group chat. |
| H | A hospital's medical devices run an operating system that stopped receiving patches in 2019 and cannot be replaced for two more years. |

## Answer these

1. Place A–H on the grid. Write the letter in the cell, then fill in the table below.
2. For every scenario scoring 10 or above, name the **one** control that would drop it by the most, and say whether it reduces likelihood or impact.
3. Rank your top three. Defend the ranking in one sentence each — the ranking is worth more than the number.
4. Find the scenario where the impact is highest but the risk score is not. Explain why "worst outcome" and "first fix" are different questions.

| Scenario | Likelihood | Impact | Risk | Control that moves it most | Reduces |
|---|---|---|---|---|---|
| A | ___ | ___ | ___ | ___ | ___ |
| B | ___ | ___ | ___ | ___ | ___ |
| C | ___ | ___ | ___ | ___ | ___ |
| D | ___ | ___ | ___ | ___ | ___ |
| E | ___ | ___ | ___ | ___ | ___ |
| F | ___ | ___ | ___ | ___ | ___ |
| G | ___ | ___ | ___ | ___ | ___ |
| H | ___ | ___ | ___ | ___ | ___ |
