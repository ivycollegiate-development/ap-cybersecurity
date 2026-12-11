# U4 L15 Quiz — Flex Day Retrieval

**4 multiple-choice questions · 5 minutes · closed notes.** Unit 4 detection topics; the results drive the period's re-teach stations.

**Name:** ____________________________  **Score:** ______ / 4

---

**1.** Which statement correctly distinguishes signature-based from behavioural detection?

A. Behavioural detection is only for network traffic
B. Signature detection catches unknown malware
C. They are the same technique with different vendors
D. Signature detection matches known patterns and is fast and precise on known threats; behavioural detection models what is normal and catches unknown activity at the cost of more false positives

**2.** What does EDR add over traditional antivirus?

A. A graphical console
B. Continuous recording of process, file, registry, network, and user activity with the ability to respond on the host and reconstruct an incident afterwards
C. Faster signature updates
D. Disk encryption

**3.** A HIDS on a file server alerts on a modified system binary. Which next step establishes whether this is malicious?

A. Reimage the server immediately
B. Disable the rule, since updates change binaries
C. Compare the file's hash and signature against the vendor's package, check the change time against the patch log, and check what process made the write
D. Reboot and see whether the alert returns

**4.** Which configuration change most reduces alert fatigue without losing detection?

A. Baselining known-benign patterns per rule, then alerting only on deviation, and reviewing what remains weekly
B. Raising the threshold on every rule
C. Disabling rules that fire more than 100 times a day
D. Routing all alerts to a shared inbox

---

## Answer Key (teacher copy)

| # | Answer | Rationale |
|---|---|---|
| 1 | D | Known-good-model versus known-bad-pattern, with the false-positive trade stated |
| 2 | B | Telemetry, response, reconstruction |
| 3 | C | Verify provenance before acting; the patch log is the cheapest explanation to rule out |
| 4 | A | Tune by baseline; blanket thresholds and blanket disabling both lose signal |

**Item notes.** Item 3 is the re-teach station most often needed — students jump to reimaging. Item 4 is the item that separates operational thinking from vocabulary recall.
