# U4 L8: Pre-Lab — Device Hardening Workshop Preparation (PAPER DAY)

**No HW quiz.** The 3 MCQ held from U4 L4 ran at the start of U4 L7.

**Learning Objectives:**
- 4.3.A Explain device hardening — the baseline of settings that closes a documented class of attack rather than a single exploit
- 4.3.B Evaluate patch management — why an unpatched service is a schedule, not a risk
- 4.3.C Analyze configuration weaknesses by mapping each one to the technique it enables

**Materials:** `Worksheets/U4-L08-Device-Hardening-PreLab.md` (printed, one per student, 160 lines, four parts), MITRE ATT&CK Enterprise technique list (printed reference or projected), whiteboard. **No computers.** The workshop itself is the U4 L11 lab.

---

## Activities

1. **Hook (5 min):** Read the scenario aloud — a fab controller cluster on Ubuntu 22.04 with nine misconfigurations, mapped to ATT&CK. "Nothing here is a zero-day. Every one of these has been on a checklist since 2015. That is the lesson." Ask how a machine this valuable reached this state; take three answers and keep them — they are the answer to "why hardening fails" at the end of the period.

2. **Part 1 — MITRE mapping, guided (18 min):** Work items 1–9 as a class, one at a time, students write, you confirm. Do not hand out the IDs. The mapping students must reach:
   - SSH password auth enabled → **T1110 Brute Force** (and T1078 Valid Accounts once guessed)
   - SSH root login permitted → **T1078 Valid Accounts**
   - SSH empty passwords allowed → **T1078**, and it removes authentication rather than weakening it
   - sudo NOPASSWD for apt → **T1548.003 Sudo and Sudo Caching**
   - `/opt/tsmc/scripts` mode 777 → **T1222 File and Directory Permissions Modification**
   - auditd absent → **T1562.001 Disable or Modify Tools** (no record of the attempt)
   - UFW inactive → **T1562.004 Disable or Modify System Firewall**
   - `ptrace_scope = 0` → **T1055 Process Injection** (debug attach across processes)
   - unattended-upgrades disabled → **T1190 Exploit Public-Facing Application**, because the patch never lands

   Push on the two that students argue about: auditd is not a control that stops the attack, it is the control that makes the attack *visible*; and 777 is not about the attacker getting in, it is about what they can change once in.

3. **Part 2 — SSH hardening (8 min):** Three lines to correct. Require: `PasswordAuthentication no`, `PermitRootLogin no`, `PermitEmptyPasswords no`. Then the follow-up question that separates memorisation from understanding: **"what breaks when you set PasswordAuthentication to no?"** Answer: key distribution and recovery, which is why the wrong fix is often applied — disabling it before keys exist locks the operators out of the fab.

4. **Parts 3 and 4 — remaining questions (10 min):** Firewall default-deny, file permissions, unattended-upgrades configuration, then the synthesis question: rank the nine by *exploitability from the network* rather than by how bad they look. Expected landing: SSH password auth and UFW inactive first; auditd and upgrades are detection and durability, ranked lower for immediate risk but higher for a forensic timeline.

5. **Exit ticket (4 min):** "Pick the misconfiguration that took the longest to appear and the shortest to fix, and say why those are different." Collect.

**Homework (due 11:59 PM — completed worksheet at the start of U4 L11):** Finish any unanswered parts. The lab in U4 L11 hardens this exact baseline with Ansible; a student who arrives without the mapping will spend the period reading rather than fixing.

---

## Assessment Notes

- **Graded:** pre-lab worksheet, 25 pts (9 mapping, 4 SSH, 6 firewall/permissions, 6 synthesis).
- **Accept technique ID or name, not both required.** A correct name with a wrong ID earns the mark; an ID with no name does not.
- **Common errors:** calling SSH misconfigurations "weak passwords"; mapping 777 to a privilege-escalation technique when it is a permissions-modification one; treating auditd as prevention.
- **Pacing:** Part 1 is the period. If short, cut the ranking in step 4, not the mapping.
