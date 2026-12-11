# U4 L12 Quiz — Host IDS Lab

**3 multiple-choice questions · 5 minutes · closed notes.** Required before the lab repo is cloned.

**Name:** ____________________________  **Score:** ______ / 3

---

**1.** Which statement correctly distinguishes a HIDS from a NIDS?

A. A HIDS is a NIDS installed on a server
B. A HIDS blocks traffic; a NIDS only logs
C. A HIDS inspects a host's files, processes, and logs and can see activity that never leaves the machine in readable form; a NIDS inspects network traffic and cannot see inside encrypted sessions or local-only actions
D. They collect identical data

**2.** Which log sources does a host-based sensor most directly consume?

A. Firewall counters from the perimeter
B. NetFlow records from the switch
C. DNS query logs from the resolver
D. Operating-system event logs, file-integrity records, process creation, authentication events, and service changes

**3.** A file-integrity rule alerts on every change to `/etc/` and produces 200 alerts a day, nearly all from package updates. Which change reduces false positives without losing the signal?

A. Disable the rule
B. Baseline the approved package-update process, exclude its known write pattern, and alert on writes outside that pattern — including the modification of the baseline itself
C. Raise the alert threshold to 200 a day
D. Alert only on Mondays

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | C | Host visibility versus network visibility; the encrypted-traffic boundary is the cleanest test |
| 2 | D | Host telemetry, not network metadata |
| 3 | B | Tune by known-benign pattern, and protect the baseline — disabling loses the signal entirely |

**Item notes.** Item 1 is the item students must get right before the lab; a student who confuses HIDS with NIDS will misread every task in the repo.
