# U4 L16 Answer Key — Mock MCQ: Unit 4 Practice Exam

**Teacher Use Only**

---

## Answer Key with Explanations

| Q | Answer | Explanation | CED |
|---|--------|-------------|-----|
| 1 | **B** | Attack surface = all reachable entry points (ports, services, accounts, APIs). Not vuln count (A), not likelihood (C), not impact (D). | 4.1.B |
| 2 | **B** | Disabling unnecessary exposed ports reduces entry points = attack surface reduction. | 4.1.B |
| 3 | **A** | T1190 = Exploit Public-Facing Application (Initial Access). T1068 = PrivEsc, T1110 = Brute Force, T1505 = Persistence. | 4.1.A |
| 4 | **B** | Default credentials are the **most critical** risk — immediate remote access. Telnet/FTP (C) and kernel (A) are secondary; firewall (D) doesn't fix the root cause. | 4.1.C |
| 5 | **B** | Attack surface = reachable code/entry points; vulnerabilities = flaws in that surface. Vulns are a subset of attack surface, but "reachable vulnerabilities" is the precise relationship. | 4.1.C |
| 6 | **B** | TOTP app = possession factor (something you have). Password = knowledge, biometric = inherence. | 4.2.A |
| 7 | **B** | Unsalted hashes → rainbow table attack is instant. Salting defeats rainbow tables. Online brute force (A) is slower; timing (C) needs live target; spray (D) needs many accounts. | 4.2.B |
| 8 | **B** | Algorithm confusion: attacker signs with public key using HS256 (symmetric), verifier accepts it because public key is used as HMAC secret. | 4.2.C |
| 9 | **D** | `valid_window=5` means current interval ±5 = 11 valid codes (5 past + current + 5 future). | 4.2.D |
| 10 | **C** | Salting protects **offline** hash cracking. Credential stuffing is an **online** attack using breached passwords — salt doesn't help. MFA (B), rate limiting (A), breached check (D) all mitigate stuffing. | 4.2.B |
| 11 | **B** | Least privilege = minimum necessary permissions for role. Not "no permissions" (A), not "all standard" (C), not "separate admin accounts" (D — that's privilege separation). | 4.3.A |
| 12 | **A** | `shell` module always reports `changed=True` because Ansible can't know if the command actually changed state. Use `lineinfile` for idempotent edits. | 4.3.B |
| 13 | **B** | `ptrace_scope`: 0=any, 1=parent only, 2=admin only (CAP_SYS_PTRACE), 3=none. | 4.3.C |
| 14 | **B** | `-F perm=w` = write permission. Rule triggers on write to `/etc/shadow`. | 4.3.C |
| 15 | **B** | Security origin only = security updates. Bug fixes (non-security) come from `-updates` origin, excluded. | 4.3.D |
| 16 | **B** | HIDS = agent on host (logs, FIM, processes). NIDS = network traffic analysis (packets, flows). | 4.4.A |
| 17 | **B** | `<if_sid>` = conditional parent. Rule fires **only if** the parent rule (2900 = FIM) fired first. | 4.4.B |
| 18 | **B** | `^/home/.*/\.ssh/id_rsa$` matches any user's `.ssh/id_rsa` (e.g., `/home/alice/.ssh/id_rsa`, `/home/bob/.ssh/id_rsa`). | 4.4.B |
| 19 | **B** | Correlating multiple fields (process + path + user + network) narrows scope and reduces FP. Lowering levels (A) hides real alerts; disabling FIM (C) loses visibility; signatures only (D) misses novel attacks. | 4.4.D |
| 20 | **B** | DNS exfil = unusual query patterns (high entropy subdomains, high volume, non-DNS processes making queries). FIM on hosts (A) irrelevant; firewall port 53 (C) allows legitimate DNS; open resolvers (D) unrelated. | 4.4.C |

---

## Scoring Guide

| Score | AP Readiness |
|-------|--------------|
| 18-20 | ✅ Well prepared |
| 15-17 | ⚠️ Review weak topics |
| 12-14 | 📚 Significant review needed |
| <12 | 🔴 Re-teach required |

**Topic breakdown for targeted review:**
- 4.1 (Q1-5): ____ / 5
- 4.2 (Q6-10): ____ / 5
- 4.3 (Q11-15): ____ / 5
- 4.4 (Q16-20): ____ / 5

---

## Common Distractor Analysis

| Q | Common Wrong Answer | Why Students Pick It |
|---|---------------------|---------------------|
| 4 | C (Disable Telnet/FTP) | "Disable insecure protocols" sounds right, but creds are the immediate hole |
| 7 | A (Online brute force) | Confuses online vs offline attack context |
| 9 | B (6) | Forgets current interval counts as 1; does 5+5=10 |
| 10 | C (Salting) | Overgeneralizes "salting helps passwords" |
| 12 | B (sed modifies even if not found) | `sed` is actually idempotent for this pattern; it's the `shell` module |
| 13 | A (0) | Confuses 0=permissive with 1=restricted |
| 17 | A (inherits) | Confuses `<if_sid>` with `<rule>` inheritance |
| 19 | A (lower levels) | Confuses "reduce alert volume" with "reduce false positives" |

---

## Teacher Notes

- **Timing:** 25 minutes simulates ~1.25 min/q (AP exam pace)
- **No calculator, no references** — matches AP conditions
- **Self-score immediately** — students mark correct/incorrect, identify topics to review
- **Follow-up:** Assign review questions for any topic < 4/5