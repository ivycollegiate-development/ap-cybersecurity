# U5 L16: Detecting Attacks on Data and Applications — WAF, DLP, Audit Logs (TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ — salt versus IV, what the byte flip broke, why an unsigned binary is a supply-chain problem.

**Learning Objectives:**
- CED Topic 5.6 · Skill 3.A — Identify indicators of application attack in access and audit logs
- CED Topic 5.6 · Skill 2.B — Explain what a WAF and a DLP control each detect, and what neither can
- CED Topic 5.6 · Skill 3.B — Distinguish a real attack from a false positive

**Materials:** Slides; the audit-log worksheet and CSV (`NCIC-Audit-Log-Simulated.csv`, `NCIC-Agency-CIDR-Allowlist.csv`); Apache log format reference; the WAF rule sheet.

---

## Activities

1. **Quiz (5 min):** Collect.

2. **Hook (6 min):** "Every request to a web server leaves a trace. If you know what normal looks like, can you see the attack?" Then the standing example: a probe phase that ran for two hours with SQLi payloads before a vulnerable parameter was found. Detection is usually not the failure — *acting* on the detection is.

3. **Direct instruction — what logs contain (12 min):** Apache combined format, field by field. Status codes as evidence: 200 as success, 401/403 as a denied attempt, 404 floods as reconnaissance, 500s as a probe that broke something. Database audit logs add *who queried what*. Baselines: volume, hour of day, status-code ratios, geography. Anomaly means deviation from a baseline that existed before the incident — say that plainly, because "anomaly detection" is otherwise a magic word.

4. **Case study — NCIC audit log, part 1 (15 min):** Using the CIDR allowlist and the simulated audit log, students find queries that came from outside the permitted agency ranges, then bucket by user. This is the half of the worksheet that is a *policy* question before it is a log question: which sources are allowed at all?

5. **Direct instruction — WAF and DLP (7 min):** WAF inspects HTTP requests against pattern rules, in blocking, detection, or learning mode; rate limiting and IP reputation are the rules that catch what signature rules miss. DLP watches data leaving — pattern-based, egress-oriented, and blind to anything it cannot recognise. Neither understands intent.

6. **Exit ticket (5 min):** "The status code you would investigate first in an access log, and one sentence saying why."

**Homework (due 11:59 PM — 4 MCQ at the start of U5 L17):** Continue the NCIC worksheet through the out-of-range query set. Do not finish the timeline section — it belongs to U5 L17.

---

## Assessment Notes

- **Graded:** 4-MCQ quiz, 10 pts. NCIC part 1 collected; part 2 continues at U5 L17.
- **The worksheet is named for two periods.** Plan it as a two-stage case: policy scope at U5 L16, timeline reconstruction at U5 L17, with the same sheets carried forward.
- **False positives deserve equal time.** A DLP rule that fires on every spreadsheet is a rule that will be disabled by the people it was meant to protect.
