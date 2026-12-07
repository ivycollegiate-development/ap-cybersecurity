# U4 L6: GITHUB LAB — Authentication Bypass Lab (Jan 8, Fri — TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ on authentication factors, password storage, MFA bypass.

**Learning Objectives:**
- 4.2.A Explain authentication factors and multi-factor authentication
- 4.2.B Analyze password-based authentication vulnerabilities
- 4.2.C Analyze token-based authentication vulnerabilities
- 4.2.D Analyze multi-factor authentication bypass techniques

**Materials:** Repo: `ivycollegiate-development/apcyber-u4-auth-bypass-lab` (three vulnerable auth servers: legacy SHA-256, JWT RS256/HS256 confusion, TOTP wide window), `verify.py` (9 checks), paper fallback `paper-fallback.md`

---

## Activities

1. **Concept primer (8 min):** Three authentication factors — something you know (password), something you have (token/TOTP), something you are (biometric). MFA = 2+ factors from different categories. Common vulnerabilities: unsalted hashes, timing leaks, algorithm confusion, secret reuse, wide verification windows, replay cache failures.

2. **Lab — bypass three endpoints (30 min):** Students clone the repo, start three auth servers (`src/auth_legacy.py` on :8080, `src/auth_token.py` on :8081, `src/auth_mfa.py` on :8082), read `INCIDENT_BRIEF.md`, and write exploit scripts in `exploits/` that authenticate **without credentials**:
   - **Legacy:** Exploit unsalted SHA-256 + timing leak on user lookup → username enumeration + rainbow table / known hash
   - **Token:** Exploit JWT algorithm confusion — server accepts HS256 signed with public key → forge admin token
   - **MFA:** Exploit world-readable TOTP secret + 300s window → compute valid TOTP offline, replay within window

3. **Verification & report (7 min):** Run `python3 verify.py --test` (checks: 3 bypasses work, no hardcoded creds, report has root cause/exploit/fix/CVSS). Write `BYPASS_REPORT.md` with one section per endpoint.

**Homework (due Sun 11:59 PM — Monday Jan 11 quiz):** Finish lab. Pre-read 4.2 Certificate & Token Auth.

**Differentiation / ELL support:** Paper fallback (`paper-fallback.md`) provides worksheet version analyzing the same three vulnerabilities without running code. Vulnerabilities are structural (code patterns) not tool-specific.

---

## Appendix — Vulnerability Details (TEACHER ONLY)

**File:** `src/auth_legacy.py` — `verify_password()` leaks username existence via timing (dummy hash + sleep) and stores unsalted SHA-256. Exploit: enumerate users, then use known hash for "admin" (`5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8` = "password").

**File:** `src/auth_token.py` — `verify_token()` accepts `algorithms=["RS256", "HS256"]` and uses the public key for both. Exploit: sign malicious payload with public key as HMAC secret using HS256. Public key printed at startup.

**File:** `src/auth_mfa.py` — `verify_mfa()` uses `valid_window=5` (300 seconds), secrets in world-readable dict, in-memory replay cache lost on restart. Exploit: read secret, compute TOTP for current±5 intervals, replay works until restart.

**Expected student errors:**
- Hardcoding credentials in exploits (verifier catches via AST)
- Missing report sections (root cause, exploit steps, fix, CVSS)
- Not running verification before submit

**CVSS 4.0 guidance:** Most severe is JWT algorithm confusion (network exploitable, no auth, high impact) → CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N = 9.3 Critical

---

## Assessment Notes

- **Grading focus:** All 9 verification checks pass. Report quality: specific fixes (not "use better crypto"), correct CVSS vector.
- **Common Core:** Lab infrastructure unchanged — three HTTP servers in-repo, no new accounts, ~10s startup.
- **Paper fallback:** `paper-fallback.md` carries equivalent worksheet; students analyze code snippets and write fixes.