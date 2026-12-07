# U4 L16 Worksheet — Mock MCQ: Unit 4 Practice Exam

**Name:** ________________________  **Period:** ___  **Date:** Jan 28, 2027

**Instructions:** 20 questions, 25 minutes. No notes, no devices. Score yourself using the answer key.

---

## Topic 4.1: Device Vulnerabilities & Attack Surface (5 questions)

**1.** Which of the following **best** describes "attack surface"?
   A. The total number of vulnerabilities in a system
   B. The sum of all entry points an attacker can exploit
   C. The likelihood a vulnerability will be exploited
   D. The impact of a successful attack

**2.** A web server runs on port 80, SSH on port 22, and a database on port 5432 (exposed to LAN). The admin disables the database port from external access. This is an example of:
   A. Patch management
   B. Attack surface reduction
   C. Least privilege
   D. Defense in depth

**3.** Which MITRE ATT&CK technique describes an adversary exploiting a public-facing application?
   A. T1190 — Exploit Public-Facing Application
   B. T1068 — Exploitation for Privilege Escalation
   C. T1110 — Brute Force
   D. T1505 — Server Software Component

**4.** An IoT device has: default credentials (admin/admin), Telnet enabled, FTP enabled, and an outdated kernel. The **first** hardening step should be:
   A. Update the kernel
   B. Change default credentials
   C. Disable Telnet and FTP
   D. Enable firewall

**5.** CED 4.1.C asks students to "Explain the relationship between vulnerabilities and attack surface." Which statement is **most accurate**?
   A. Every vulnerability increases attack surface by exactly one
   B. Attack surface is the set of reachable vulnerabilities
   C. Vulnerabilities are a subset of attack surface
   D. They are unrelated concepts

---

## Topic 4.2: Authentication (5 questions)

**6.** Which authentication factor category does a **TOTP authenticator app** belong to?
   A. Something you know
   B. Something you have
   C. Something you are
   D. Somewhere you are

**7.** A password database stores **unsalted SHA-256** hashes. An attacker obtains the database. The **most efficient** attack is:
   A. Online brute force
   B. Rainbow table lookup
   C. Timing attack on login
   D. Password spray

**8.** A JWT is signed with RS256. The verification code accepts `algorithms=["RS256", "HS256"]` and uses the **public key** for both. This enables:
   A. Key confusion attack
   B. Algorithm confusion attack
   C. Signature stripping attack
   D. Replay attack

**9.** TOTP uses a 30-second interval and `valid_window=5`. How many **consecutive** TOTP values are valid at any moment?
   A. 5
   B. 6
   C. 10
   D. 11

**10.** Which of the following is **not** a defense against credential stuffing?
   A. Rate limiting login attempts
   B. Multi-factor authentication
   C. Salting password hashes
   D. Breached password checking (e.g., HaveIBeenPwned)

---

## Topic 4.3: Protecting Devices (5 questions)

**11.** The principle of **least privilege** means:
   A. Users have no permissions by default
   B. Users have only permissions necessary for their role
   C. All users are standard (non-admin)
   D. Admins use separate accounts for admin tasks

**12.** An Ansible task uses `shell: sed -i 's/foo/bar/' /etc/file`. Why is this **not idempotent**?
   A. `shell` module always reports changed
   B. `sed` modifies the file even if pattern not found
   C. Running twice changes `bar` to `baz`
   D. Ansible cannot track `shell` commands

**13.** Which `kernel.yama.ptrace_scope` value allows **only** parent processes to ptrace children?
   A. 0
   B. 1
   C. 2
   D. 3

**14.** `auditd` rule: `-a always,exit -F path=/etc/shadow -F perm=w -k shadow_write`
   This rule logs events when:
   A. `/etc/shadow` is read
   B. `/etc/shadow` is written
   C. Any file in `/etc` is written
   D. Any file is written by root

**15.** `unattended-upgrades` is configured with only `"${distro_id}:${distro_codename}-security"`. Which updates are **excluded**?
   A. Kernel security updates
   B. Application bug fixes (non-security)
   C. Critical vulnerability patches
   D. All of the above are included

---

## Topic 4.4: Detecting Attacks (5 questions)

**16.** What is the **primary** difference between HIDS and NIDS?
   A. HIDS uses signatures; NIDS uses anomalies
   B. HIDS runs on the host; NIDS monitors network traffic
   C. HIDS detects malware; NIDS detects intrusions
   D. HIDS is host-based; NIDS is cloud-based

**17.** A Wazuh rule has `<if_sid>2900</if_sid>`. This means:
   A. The rule inherits from rule 2900
   B. The rule triggers only if rule 2900 fired first
   C. The rule is a child of rule 2900 in the tree
   D. The rule replaces rule 2900

**18.** A rule uses `<field name="file" type="pcre2">^/home/.*/\.ssh/id_rsa$</field>`. This pattern matches:
   A. Any file named `id_rsa` anywhere
   B. `id_rsa` in any user's `.ssh` directory
   C. Only `/home/user/.ssh/id_rsa` for user "user"
   D. SSH public keys only

**19.** To reduce false positives, a detection engineer should:
   A. Lower all rule levels to 1
   B. Correlate multiple fields (process + path + user + network)
   C. Disable FIM rules
   D. Use only signature-based detection

**20.** MITRE ATT&CK technique **T1048.003** (Exfiltration Over Alternative Protocol: DNS) is best detected by:
   A. FIM on `/etc/hosts`
   B. Monitoring for unusual DNS query volume/entropy from non-DNS processes
   C. Checking firewall logs for port 53
   D. Scanning for open DNS resolvers

---

## Answer Sheet

| Q | Answer |
|---|--------|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |
| 6 | |
| 7 | |
| 8 | |
| 9 | |
| 10 | |
| 11 | |
| 12 | |
| 13 | |
| 14 | |
| 15 | |
| 16 | |
| 17 | |
| 18 | |
| 19 | |
| 20 | |

**Score:** ____ / 20