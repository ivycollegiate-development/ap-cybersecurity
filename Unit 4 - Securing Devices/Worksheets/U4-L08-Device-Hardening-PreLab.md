# U4 L8 Worksheet — Pre-Lab: Device Hardening Workshop Preparation

**Name:** ________________________  **Period:** ___  **Date:** Jan 12, 2027

---

## Scenario Preview
**TSMC Fab 18A** — EUV lithography controller cluster running Ubuntu 22.04. Baseline has 9 misconfigurations mapped to MITRE ATT&CK. You will harden it using Ansible on Jan 15.

---

## Question 1: MITRE Mapping (9 pts)

Match each baseline issue to its MITRE ATT&CK technique.

| # | Baseline Issue | MITRE Technique (ID + Name) |
|---|----------------|-----------------------------|
| 1 | SSH password authentication enabled | ___________________________ |
| 2 | SSH root login permitted | ___________________________ |
| 3 | SSH empty passwords allowed | ___________________________ |
| 4 | sudo NOPASSWD for apt command | ___________________________ |
| 5 | `/opt/tsmc/scripts` directory mode 777 | ___________________________ |
| 6 | auditd not installed / not running | ___________________________ |
| 7 | UFW firewall inactive (default allow) | ___________________________ |
| 8 | `kernel.yama.ptrace_scope = 0` | ___________________________ |
| 9 | unattended-upgrades disabled | ___________________________ |

---

## Question 2: SSH Hardening (4 pts)

**Current `/etc/ssh/sshd_config` (excerpt):**
```ssh
PasswordAuthentication yes
PermitRootLogin yes
PermitEmptyPasswords yes
```

**Write the corrected lines:**
```
PasswordAuthentication ________
PermitRootLogin ________
PermitEmptyPasswords ________
```

**What command reloads SSH after changes?** ________________________________________

---

## Question 3: Sudoers Risk (3 pts)

**Current `/etc/sudoers.d/admin`:**
```
admin ALL=(ALL) NOPASSWD: /usr/bin/apt
```

**a) What attack does this enable?** __________________________________________________

**b) MITRE technique ID:** ___________________________________________________________

**c) Correct line (admin still needs apt, but with password):**
```
admin ALL=(ALL) ___________________________________________________________
```

---

## Question 4: Directory Permissions (3 pts)

**`/opt/tsmc/scripts` is currently `drwxrwxrwx root root` (mode 777).**

**a) What cron job uses this directory?**
______________________________________________________________________________

**b) If attacker writes to this directory, what runs as root?**
______________________________________________________________________________

**c) Correct `stat` output after fix:**
```
  File: /opt/tsmc/scripts
  Access: (0755/drwxr-xr-x)  Uid: (    0/    root)   Gid: (    0/    root)
```

---

## Question 5: Logging & Monitoring (4 pts)

**a) What package provides `auditd`?** ________________________________________________

**b) One audit rule to watch `/opt/tsmc/scripts` for writes:**
```
-a always,exit -F path=/opt/tsmc/scripts -F perm=w -k tsmc_scripts
```
**Explain each flag:**
- `-a always,exit` = ________________________________________________
- `-F path=...` = ___________________________________________________
- `-F perm=w` = _____________________________________________________
- `-k tsmc_scripts` = ________________________________________________

---

## Question 6: Firewall & Kernel (4 pts)

**a) UFW commands to enable with default deny incoming:**
```
sudo ufw ________________________________________
sudo ufw ________________________________________
sudo ufw ________________________________________
```

**b) `kernel.yama.ptrace_scope` values:**
- `0` = _____________________________________________________________
- `1` = _____________________________________________________________
- `2` = _____________________________________________________________
- `3` = _____________________________________________________________

**c) Sysctl config file location:** `/etc/sysctl.d/________________________`

---

## Question 7: Unattended Upgrades (3 pts)

**a) Package name:** _______________________________________________________________

**b) Key config file:** `/etc/apt/apt.conf.d/________________________`

**c) Line to enable security updates only:**
```
Unattended-Upgrade::Allowed-Origins { "${distro_id}:${distro_codename}-security"; };
```

---

## Question 8: Ansible Idempotency (3 pts)

**Why does this task fail idempotency on second run?**
```yaml
- name: Disable password auth
  shell: sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
```

**Rewrite using `lineinfile` module (idempotent):**
```yaml
- name: Disable password auth
  lineinfile:
    path: ___________________________________
    regexp: ___________________________________
    line: ___________________________________
    state: present
  notify: ___________________________________
```

---

## Question 9: Verification Preview (3 pts)

**The verifier checks each mitigation + idempotency. What command proves idempotency?**
______________________________________________________________________________

**Expected output on second run:** `changed=0` in PLAY RECAP.