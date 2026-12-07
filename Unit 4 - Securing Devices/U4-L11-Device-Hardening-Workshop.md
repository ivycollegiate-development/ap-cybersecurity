# U4 L11: GITHUB LAB — Device Hardening Workshop (Jan 15, Fri — TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ on least privilege, attack surface reduction, patch management.

**Learning Objectives:**
- 4.3.A Explain host hardening principles (least privilege, attack surface reduction)
- 4.3.B Implement secure configuration baselines
- 4.3.C Configure logging and monitoring for anomaly detection
- 4.3.D Apply patches and updates to mitigate known vulnerabilities

**Materials:** Repo: `ivycollegiate-development/apcyber-u4-device-hardening-lab` (Ansible playbook + 9 TODO tasks), Ubuntu 22.04 lab VM (fresh snapshot), `verify.py` (10 checks: 9 mitigations + idempotency), paper fallback `paper-fallback.md`

---

## Activities

1. **Concept primer (8 min):** Hardening = reducing attack surface + least privilege + secure defaults + monitoring. MITRE ATT&CK mapping: each misconfiguration maps to a technique. Idempotency = re-runnable without drift. Ansible chosen for: declarative, idempotent, auditable, runs locally via `--connection=local`.

2. **Lab — implement 9 mitigations (30 min):** Students edit `hardening/tasks/main.yml` to fix the TSMC Fab 18A baseline:
   | # | Baseline Issue | MITRE | Mitigation |
   |---|----------------|-------|------------|
   | 1 | SSH password auth enabled | T1110.001 | `PasswordAuthentication no` |
   | 2 | SSH root login enabled | T1110.001 | `PermitRootLogin no` |
   | 3 | SSH empty passwords allowed | T1110.003 | `PermitEmptyPasswords no` |
   | 4 | sudo NOPASSWD for apt | T1548.003 | Remove NOPASSWD line |
   | 5 | `/opt/tsmc/scripts` mode 777 | T1574.011 | `mode: 0755, owner: root` |
   | 6 | auditd not installed | T1562.001 | Install auditd, enable service |
   | 7 | UFW inactive (default allow) | T1021.002 | Enable UFW, default deny incoming |
   | 8 | `kernel.yama.ptrace_scope = 0` | T1055.002 | Set to 1 via sysctl |
   | 9 | unattended-upgrades disabled | T1190 | Enable for security updates |

   Run: `ansible-playbook hardening/playbook.yml --connection=local` (idempotent — second run shows `changed=0`)

3. **Verification & report (7 min):** Run `python3 verify.py --test` (checks each mitigation + idempotency). Write `HARDENING_REPORT.md` with mitigation table + evidence.

**Homework (due Sun 11:59 PM — Tuesday Jan 19 quiz):** Finish lab. Pre-read 4.3 Protecting Devices (FRQ prep).

**Differentiation / ELL support:** Paper fallback (`paper-fallback.md`) provides MITRE mapping table and SSH/sudo/config exercises without VM. All mitigations are config-file edits — structurally identical to worksheet.

---

## Appendix — Baseline VM Details (TEACHER ONLY)

**VM:** Ubuntu 22.04 LTS, user `admin` (sudo), fresh snapshot per student.
**Pre-seeded misconfigurations:**
- `/etc/ssh/sshd_config`: `PasswordAuthentication yes`, `PermitRootLogin yes`, `PermitEmptyPasswords yes`
- `/etc/sudoers.d/admin`: `admin ALL=(ALL) NOPASSWD: /usr/bin/apt`
- `/opt/tsmc/scripts`: `mode 777, owner root` (cron runs scripts here as root via `/etc/cron.d/tsmc-sync`)
- `auditd`: not installed
- `ufw`: inactive
- `/etc/sysctl.d/99-hardening.conf`: absent, `kernel.yama.ptrace_scope = 0`
- `unattended-upgrades`: not installed

**Verification commands (verifier uses these):**
- `sshd -T | grep -i passwordauthentication` → `no`
- `sshd -T | grep -i permitrootlogin` → `no`
- `sshd -T | grep -i permitemptypasswords` → `no`
- `grep -r NOPASSWD /etc/sudoers* | grep apt` → no matches
- `stat -c '%a %U %G' /opt/tsmc/scripts` → `755 root root`
- `systemctl is-active auditd` → `active`
- `ufw status` → `active` + `default deny`
- `sysctl kernel.yama.ptrace_scope` → `1`
- `grep -r 'Unattended-Upgrade.*1' /etc/apt/apt.conf.d/` → matches

**Idempotency check:** Second playbook run must show `changed=0` in PLAY RECAP.

**Expected student errors:**
- Forgetting handlers for SSH changes (service restart)
- Not making apt tasks idempotent (state: present handles it)
- Missing `become: yes` on tasks needing root
- Hardcoding values instead of using Ansible modules (lineinfile, file, sysctl, ufw, apt)

---

## Assessment Notes

- **Grading focus:** All 10 verification checks pass. Report: clear mitigation table, evidence from verifier output.
- **Common Core:** Lab infrastructure unchanged — Ansible pre-installed on VM, runs locally, no external deps.
- **Paper fallback:** `paper-fallback.md` carries MITRE mapping table, SSH/sudo config exercises, audit rule writing.