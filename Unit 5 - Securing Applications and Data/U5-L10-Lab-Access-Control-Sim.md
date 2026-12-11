# U5 L10: LAB — Access Control Simulation (GITHUB LAB)

**⚡ No HW quiz.** Lab day.

**Learning Objectives:**
- CED Topic 5.2 · Skill 2.D — Configure roles, permissions, and users in a simulated system
- CED Topic 5.2 · Skill 2.B — Test whether a permission set enforces least privilege
- CED Topic 5.2 · Skill 4.D — Document the misconfiguration and its fix

**Materials:** VPS + code-server, cloned `apcyber-u5-access-control-lab`, the U5 L09 ICA matrix as reference, terminal for the `chmod` portion.

---

## Activities

1. **Setup (6 min):** Repo cloned into the VPS, README open. Restate the two halves: matrix configuration, then filesystem permissions. Both are graded.

2. **Configure the roles (18 min):** Healthcare clinic scenario. Six roles — doctor, nurse, receptionist, lab tech, billing, administrator — twelve permissions, eight users. Then the violation check: can a nurse read billing? can a receptionist edit medical records? Every "yes" where the answer should be "no" is a finding to log, not a bug to hide.

3. **Reduce to least privilege (8 min):** For each role, remove the permissions no task requires, and record what a user in that role can no longer do. That second list is the cost of the control, and it is what management always asks about.

4. **Filesystem permissions (13 min):** Read `ls -l` into octal — `rwxr-x---` is 750, `rw-r--r--` is 644. Then set from a requirement in words: web root 755, config file 640, a script executable by all. Then the FRQ shape: given a directory listing, name the permission that is too broad and the command that fixes it.

5. **Exit ticket (5 min):** "One role you over-permissioned at first, and the permission you removed."

**Homework (due 11:59 PM — lab repo committed before U5 L11):** Commit the matrix and the terminal output. Both halves must be present; half a lab is a half mark.

---

## Assessment Notes

- **Graded:** repo — matrix correctness, least-privilege reduction, `chmod` answers, committed evidence.
- **`chmod` is tested directly on the AP exam.** Hold the class to the octal conversion until every student can do it without the table; it is cheap marks they lose by hesitating.
- **Expect the matrix tool to expose one modelling error in the scenario.** If a role genuinely cannot do its job under the intended permissions, say so — that is what the simulation is for.
