# U4 Vocabulary Reference — Topics 4.1-4.4

**AP Cybersecurity — Unit 4: Securing Devices**
**CED Standards:** 4.1.A-D, 4.2.A-D, 4.3.A-D, 4.4.A-D

---

## Topic 4.1: Device Vulnerabilities & Attack Surface

| Term | Definition | CED Ref |
|------|------------|---------|
| **Attack surface** | The sum of all entry points (network ports, services, accounts, APIs, physical interfaces) an attacker can exploit to compromise a device or system. | 4.1.B |
| **Attack vector** | A specific path or method by which an attacker gains unauthorized access (e.g., phishing, exploit, default credentials). | 4.1.A |
| **Vulnerability** | A weakness in a system that can be exploited by a threat actor. CVE = Common Vulnerabilities and Exposures identifier. | 4.1.A |
| **Exploit** | Code or technique that takes advantage of a vulnerability to cause unintended behavior. | 4.1.A |
| **CVE** | Common Vulnerabilities and Exposures — standardized identifier for known vulnerabilities (e.g., CVE-2021-44228). | 4.1.A |
| **CVSS** | Common Vulnerability Scoring System — standardized severity rating (0-10). v4.0 uses Base/Threat/Environmental metrics. | 4.1.D |
| **Zero-day** | A vulnerability unknown to the vendor / no patch available. | 4.1.A |
| **Patch management** | Process of identifying, testing, and deploying software updates to fix vulnerabilities. | 4.1.D |
| **End-of-life (EOL)** | Software/hardware no longer receiving security updates from vendor. | 4.1.D |
| **IoT / OT / ICS** | Internet of Things / Operational Technology / Industrial Control Systems — specialized device classes with unique attack surfaces. | 4.1.A |
| **Supply chain attack** | Compromise of a trusted third-party component (software, hardware, service) to target downstream victims. | 4.1.A |

---

## Topic 4.2: Authentication

| Term | Definition | CED Ref |
|------|------------|---------|
| **Authentication factor** | Category of credential: Knowledge (something you know), Possession (something you have), Inherence (something you are). | 4.2.A |
| **Multi-factor authentication (MFA)** | Authentication requiring 2+ factors from **different** categories. 2FA = 2 factors. | 4.2.A |
| **Single-factor authentication** | Authentication using only one factor (e.g., password only). | 4.2.A |
| **Password hash** | One-way cryptographic transformation of a password. Stored instead of plaintext. | 4.2.B |
| **Salt** | Random per-user data added before hashing to defeat rainbow tables and identical-hash detection. | 4.2.B |
| **Pepper** | Secret application-wide value added before hashing (stored separately, e.g., in HSM). | 4.2.B |
| **Rainbow table** | Precomputed table mapping hashes to plaintexts for unsalted hashes. | 4.2.B |
| **Timing attack** | Side-channel attack inferring secrets from variations in execution time (e.g., string comparison). | 4.2.B |
| **Constant-time comparison** | Comparison that takes identical time regardless of input (prevents timing leaks). | 4.2.B |
| **JWT (JSON Web Token)** | Compact, URL-safe token: `header.payload.signature`. Used for stateless auth. | 4.2.C |
| **JWS / JWE** | JSON Web Signature (signed) / JSON Web Encryption (encrypted). JWT is typically JWS. | 4.2.C |
| **Algorithm confusion** | Verifier accepts a different algorithm than intended (e.g., RS256 token verified with HS256 using public key). | 4.2.C |
| **`none` algorithm** | JWT with `alg: "none"` — no signature verification. Must be rejected. | 4.2.C |
| **TOTP** | Time-based One-Time Password (RFC 6238). `TOTP = HMAC-SHA1(secret, floor(time/30))`. | 4.2.D |
| **HOTP** | HMAC-based One-Time Password (RFC 4226). Counter-based, not time-based. | 4.2.D |
| **Valid window** | Number of adjacent intervals accepted (e.g., `window=5` = ±5 intervals = 11 valid codes). | 4.2.D |
| **Replay attack** | Capturing a valid authentication message and re-sending it. | 4.2.D |
| **Replay cache / nonce** | Server-side record of recently used OTPs to prevent reuse. | 4.2.D |
| **FIDO2 / WebAuthn** | Passwordless auth using public key credentials (hardware keys, platform authenticators). | 4.2.D |
| **Passkey** | FIDO2 credential synced across devices (Apple/Google/Microsoft password managers). | 4.2.D |
| **Certificate-based auth** | X.509 certificates (TLS client certs, mTLS) — possession of private key proves identity. | 4.2.C |
| **mTLS** | Mutual TLS — both client and server present certificates. | 4.2.C |

---

## Topic 4.3: Protecting Devices

| Term | Definition | CED Ref |
|------|------------|---------|
| **Hardening** | Reducing attack surface by disabling unneeded services, applying secure configs, removing default credentials. | 4.3.A |
| **Least privilege** | Accounts/processes run with minimum permissions necessary for their function. | 4.3.A |
| **Attack surface reduction** | Disabling/removing unnecessary services, ports, protocols, accounts, features. | 4.3.A |
| **Secure baseline** | Documented, tested, hardened configuration applied consistently across fleet. | 4.3.B |
| **Configuration drift** | Deviation from baseline over time due to manual changes, updates, failures. | 4.3.B |
| **Idempotency** | Operation produces same result whether run once or many times (key for config management). | 4.3.B |
| **Infrastructure as Code (IaC)** | Managing infrastructure via machine-readable definition files (Ansible, Terraform, etc.). | 4.3.B |
| **Ansible** | Agentless, declarative IaC tool. Uses YAML playbooks, runs over SSH. | 4.3.B |
| **`lineinfile` vs `shell`** | `lineinfile` is idempotent; `shell` always reports changed. | 4.3.B |
| **`auditd`** | Linux audit daemon — logs security-relevant events (file access, syscalls, logins). | 4.3.C |
| **Audit rule syntax** | `-a always,exit -F path=/file -F perm=w -k keyname` | 4.3.C |
| **UFW / iptables / nftables** | Linux firewall tools. UFW = Uncomplicated Firewall (frontend). | 4.3.C |
| **Default deny** | Firewall policy: block all incoming unless explicitly allowed. | 4.3.C |
| **`ptrace_scope`** | Kernel YAMA LSM setting: 0=any, 1=parent, 2=admin (CAP_SYS_PTRACE), 3=none. | 4.3.C |
| **Process injection** | Adversary runs code in another process's address space (T1055). `ptrace_scope=1` mitigates. | 4.3.C |
| **Unattended upgrades** | Automatic installation of security patches (Debian/Ubuntu: `unattended-upgrades` package). | 4.3.D |
| **Cron / systemd timers** | Scheduled task mechanisms. Harden: restrict write access to script dirs, use absolute paths. | 4.3.A |
| **Sudoers NOPASSWD** | Allows command execution without password — risk for privilege escalation. | 4.3.A |
| **Setuid / setgid binaries** | Executables that run with owner/group privileges. Audit and minimize. | 4.3.A |
| **Immutable infrastructure** | Replace rather than patch — eliminates drift. | 4.3.B |

---

## Topic 4.4: Detecting Attacks

| Term | Definition | CED Ref |
|------|------------|---------|
| **HIDS (Host IDS)** | Agent on host monitoring logs, FIM, processes, network connections. Examples: Wazuh, OSSEC, Auditd. | 4.4.A |
| **NIDS (Network IDS)** | Monitors network traffic for anomalies/signatures. Examples: Suricata, Zeek, Snort. | 4.4.A |
| **SIEM** | Security Information and Event Management — centralizes, correlates, alerts on logs. | 4.4.A |
| **FIM (File Integrity Monitoring)** | Detects unauthorized changes to critical files (hash comparison, inotify). | 4.4.B |
| **Wazuh rule structure** | `<rule id>`, `<if_sid>` (parent), `<field>` (PCRE2), `<description>`, `<mitre><id>`, `level` (0-15). | 4.4.B |
| **SID (Rule ID)** | Wazuh rule identifier. Key SIDs: 2900=FIM, 3100=network, 5500=process, 5700=auth. | 4.4.B |
| **PCRE2** | Perl-Compatible Regular Expressions v2 — used in Wazuh `<field type="pcre2">`. | 4.4.B |
| **Rule level (0-15)** | Severity: 0=ignore, 1-3=low, 4-7=medium, 8-11=high, 12-15=critical. | 4.4.B |
| **MITRE ATT&CK tag** | `<mitre><id>Txxxx.xxx</id></mitre>` links rule to adversary technique. | 4.4.B |
| **True positive** | Alert correctly identifies malicious activity. | 4.4.C |
| **False positive** | Alert fires on benign activity. | 4.4.C |
| **False negative** | Malicious activity occurs but no alert fires. | 4.4.C |
| **Alert fatigue** | Analysts desensitized by excessive alerts (mostly false positives). | 4.4.D |
| **Tuning** | Adjusting rules (narrow scope, correlate fields, adjust level) to reduce FP. | 4.4.D |
| **Correlation** | Combining multiple signals (e.g., process + network + file) to increase fidelity. | 4.4.D |
| **Baseline / allowlist** | Defining expected behavior; alert only on deviations. | 4.4.D |
| **Log sources** | Syslog, journalctl, auditd, FIM, process events, network events, auth logs. | 4.4.B |
| **Anomaly detection** | Statistical/ML-based detection of deviations from normal behavior. | 4.4.C |
| **Signature detection** | Pattern matching against known-bad indicators (IOCs, rule sets). | 4.4.C |

---

## MITRE ATT&CK Quick Reference (Unit 4 Relevant)

| Technique | Name | Unit 4 Topic |
|-----------|------|--------------|
| T1190 | Exploit Public-Facing Application | 4.1 |
| T1110.001 | Brute Force: Password Guessing | 4.2 |
| T1110.003 | Brute Force: Password Spraying | 4.2 |
| T1501.001 | Systemd Service Persistence | 4.4 |
| T1553.002 | Code Signing: Compile After Delivery | 4.4 |
| T1048.003 | Exfiltration Over Alternative Protocol: DNS | 4.4 |
| T1055.002 | Process Injection: Portable Executable Injection | 4.3 |
| T1548.003 | Abuse Elevation Control Mechanism: Sudo and Sudo Caching | 4.3 |
| T1574.011 | Hijack Execution Flow: Services File Permissions Weakness | 4.3 |
| T1562.001 | Impair Defenses: Disable or Modify Tools | 4.3 |
| T1021.002 | Remote Services: SMB/Windows Admin Shares | 4.3 |
| T1190 | Exploit Public-Facing Application | 4.3 |

---

## CED Standard Quick Map

| Standard | Topic | Key Vocabulary |
|----------|-------|----------------|
| 4.1.A | Explain device vulnerabilities | Vulnerability, exploit, CVE, CVSS, zero-day, supply chain |
| 4.1.B | Analyze attack surfaces | Attack surface, attack vector, reduction, IoT/OT/ICS |
| 4.1.C | Explain vulnerability/attack surface relationship | Reachable vulnerabilities, entry points |
| 4.1.D | Evaluate patch management | Patch management, EOL, CVSS prioritization |
| 4.2.A | Explain authentication factors | Knowledge, possession, inherence, MFA, 2FA |
| 4.2.B | Analyze password vulnerabilities | Hash, salt, pepper, rainbow table, timing attack, constant-time |
| 4.2.C | Analyze token vulnerabilities | JWT, JWS, algorithm confusion, `none` alg, cert auth, mTLS |
| 4.2.D | Analyze MFA bypass | TOTP, HOTP, valid window, replay, FIDO2, passkey |
| 4.3.A | Explain hardening principles | Least privilege, attack surface reduction, sudoers, setuid |
| 4.3.B | Implement secure baselines | IaC, Ansible, idempotency, drift, config management |
| 4.3.C | Configure logging/monitoring | auditd, UFW, ptrace_scope, process injection |
| 4.3.D | Apply patches/updates | Unattended upgrades, security origins, automation |
| 4.4.A | Explain HIDS | HIDS vs NIDS, agent, log sources, SIEM |
| 4.4.B | Configure log collection/rules | Wazuh, FIM, SIDs, PCRE2, rule structure, MITRE tags |
| 4.4.C | Analyze detection efficacy | TP/FP/FN, alert fatigue, anomaly vs signature |
| 4.4.D | Tune rules to reduce fatigue | Correlation, allowlisting, level adjustment, scope narrowing |