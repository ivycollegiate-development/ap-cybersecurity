# U5 L16: Detecting Attacks on Data and Applications — WAF, DLP, Audit Logs (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — salt versus IV, what the byte flip broke, why an unsigned binary is a supply-chain problem.

**Learning Objectives:**
- CED Topic 5.6 · Skill 3.A — Identify indicators of application attack in access and audit logs
- CED Topic 5.6 · Skill 2.B — Explain what a WAF and a DLP control each detect, and what neither can
- CED Topic 5.6 · Skill 3.B — Distinguish a real attack from a false positive

**Materials:** Slides; the audit-log worksheet and CSV (`NCIC-Audit-Log-Simulated.csv`, `NCIC-Agency-CIDR-Allowlist.csv`); the printed primary-source packet (Oracle Security Alert CVE-2026-35273, CISA KEV entry, FBI FBIjobs.gov statement, Raskin letter to Patel 9 Dec 2026); Apache log format reference; the WAF rule sheet.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook (4 min):** "Every request to a web server leaves a trace. If you know what normal looks like, can you see the attack?" Then the standing example: a probe phase that ran for two hours with SQLi payloads before a vulnerable parameter was found. Detection is usually not the failure — *acting* on the detection is.

3. **Direct instruction — what logs contain (10 min):** Apache combined format, field by field. Status codes as evidence: 200 as success, 401/403 as a denied attempt, 404 floods as reconnaissance, 500s as a probe that broke something. Database audit logs add *who queried what*. Baselines: volume, hour of day, status-code ratios, geography. Anomaly means deviation from a baseline that existed before the incident — say that plainly, because "anomaly detection" is otherwise a magic word.

4. **Case pair, part 1 — FBIJobs.gov vs NCIC (worksheet Part 0, 7 min):** Read the September breach and the November breach side by side. The September vector is reported — Oracle PeopleSoft CVE-2026-35273, patched 10 Jun, in CISA KEV 12 Jun, with the `/%50SEMHUB/` path-block bypass — and the November one is not confirmed at all. Students fill the four-row comparison table and label every row `[confirmed]` / `[reported]` / `[claimed]`. The point of the block: the same framework must produce two different answers, and "we don't know" is a legitimate finding when it is labelled as one.

5. **Case study — NCIC audit log, part 1 (10 min):** Using the CIDR allowlist and the simulated audit log, students find queries that came from outside the permitted agency ranges, then bucket by user. This is the half of the worksheet that is a *policy* question before it is a log question: which sources are allowed at all?

6. **Direct instruction — WAF and DLP (5 min):** WAF inspects HTTP requests against pattern rules, in blocking, detection, or learning mode; rate limiting and IP reputation are the rules that catch what signature rules miss. Close on the FBIJobs.gov lesson before you leave it: a WAF or firewall rule that blocks a literal path is a signature, not a patch — `%50` is `P`. DLP watches data leaving — pattern-based, egress-oriented, and blind to anything it cannot recognise. Neither understands intent.

7. **Exit ticket (4 min):** "The status code you would investigate first in an access log, and one sentence saying why."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L17):** Continue the NCIC worksheet through the out-of-range query set. Do not finish the timeline section — it belongs to U5 L17.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. NCIC part 1 collected; part 2 continues at U5 L17.
- **The worksheet is named for two periods.** Plan it as a two-stage case: policy scope at U5 L16, timeline reconstruction at U5 L17, with the same sheets carried forward.
- **False positives deserve equal time.** A DLP rule that fires on every spreadsheet is a rule that will be disabled by the people it was meant to protect.
