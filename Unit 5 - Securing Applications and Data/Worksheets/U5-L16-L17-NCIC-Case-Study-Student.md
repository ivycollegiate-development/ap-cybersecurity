# Current Event Analysis — NCIC/FBI National Crime Information Center Hack (26)
## Database Integrity, Warrant Accuracy, and Public-Safety Impact

**Unit:** 5 | **Periods:** 88–89 (L16–L17) | **Dates:** Jan 2027 (Tue/Wed block)
**Time:** 90 minutes across two periods (45 min each)
**CED Topics:** 5.1, 5.2, 5.3, 5.4, 5.5, 5.6 + 3.1, 3.3
**Course Skills:** Analyze Risk (1.A–1.C), Mitigate Risk (2.A–2.D), Detect Attacks (3.A–3.D), Collaborate (4.A–4.D)

---

### Background (Read First — 3 min)

**What happened:** On **November 20–21, 2026**, the FBI disclosed a breach of the **National Crime Information Center (NCIC)** — the national law-enforcement database that holds **warrants, fugitives, missing persons, criminal histories, stolen property, and protective orders**. The NCIC is the "lifeline between federal, state, and local law enforcement" used at every traffic stop and street encounter.

**Key timeline (per France 24, Nov 21):**
- **Nov 19:** FBI discovers the breach
- **Same day, hours before disclosure:** FBI Director Cash Patel appears on Fox News touting "Operation Winter Shield" (a month-old campaign urging companies to update systems) and crediting the second Trump administration for "making up for lost time" on critical infrastructure protection
- **Nov 20–21:** Breach becomes public; President Trump briefed, calls it "not good"

**Public-safety risk:** If warrant data is altered or deleted, **innocent people could be arrested** or dangerous fugitives could go free. The database is the *source of truth* for every officer in the field.

**Attribution status (as of Nov 21, 2026):**
- **[France 24 report]** Breach confirmed; NCIC targeted; warrant accuracy compromised
- **[FBI statement]** Acknowledges breach; investigation ongoing
- **[Unverified]** Attribution to specific actor; initial access vector; whether data was exfiltrated vs. modified vs. deleted; scope of records affected
- **[Claimed by government]** "Nothing to worry about," "all under control" — contradicted by cascade of incidents

**⚠️ Attribution discipline note:** In the preceding ~10 days there were also **operational outages** (FAA ground stop, NSA 3-day outage, Microsoft/Anthropic/Apple/Marriott/Gmail/Cloudflare). These are **not cyber intrusions** — they are technical failures. The course teaches you to distinguish **confirmed intrusions** (FBIJobs.gov Sept, NCIC Nov, USDA, Chase, KPMG, Uber, WV Legislature, Optimizely supply-chain) from **operational outages**. Do not conflate them.

---

### Part 0: The Control Case — FBIJobs.gov, September 2026 (Period 88 — 7 min)

**Why start here:** a framework earns its keep only if it gives *different* answers for different evidence. Two breaches hit the same agency four weeks apart. Only one of them has a publicly documented attack mechanism. Read both, then notice which questions the framework can answer and which it cannot.

**FBIJobs.gov — what is confirmed:**
- **Sep 21–22, 2026:** ShinyHunters defaced `apply.fbijobs.gov` with a seizure banner. The special-agent application portal went offline.
- **FBI statement:** "aware of claims regarding unauthorized activity affecting FBIjobs.gov and is currently investigating."

**FBIJobs.gov — reported, not confirmed by the FBI:**
- **Initial access:** CVE-2026-35273 — an unauthenticated remote-code-execution flaw in Oracle PeopleSoft PeopleTools 8.61/8.62 (CVSS 9.8), reachable through the PSEMHUB endpoint. Oracle published an out-of-band Security Alert on **10 Jun 2026**; CISA added the CVE to its Known Exploited Vulnerabilities catalog on **12 Jun 2026**. ShinyHunters had already used it as a zero-day against 100+ higher-education institutions between 27 May and 9 Jun.
- **The bypass:** organisations that did not patch blocked the endpoint path at the firewall instead. The attacker requested `/%50SEMHUB/` — `%50` is the URL encoding of `P` — and a rule matching the literal string `/PSEMHUB/` never fired. Google Cloud's Mandiant: firewall rules and path-based blocking are **not** a substitute for patching.

**FBIJobs.gov — scope, at your current level of evidence:**
- **[claimed by the attacker]** 2–3 TB stolen.
- **[reported to Congress by the FBI, cited by Rep. Jamie Raskin, letter dated 9 Dec 2026]** at least 100,000 people affected, "likely significantly higher"; the stolen material is said to include security-clearance files touching White House personnel, federal judges and congressional staff.

**Then the second incident:** the NCIC breach you analyse in Parts 1–4, discovered 19 Nov 2026. No public primary source confirms its initial access vector, what was taken, or how many records. That gap is not a flaw in the worksheet — it is the exercise.

**Write (3 min):**

| Question | FBIJobs.gov (Sept) | NCIC (Nov) | What the difference tells you |
|---|---|---|---|
| Is the initial access vector confirmed by a primary source? | | | |
| Which root-cause category can you actually check in Part 1? | | | |
| What can you NOT say about this incident, and why? | | | |
| Which response would you order first, using only what is confirmed? | | | |

> **Label every row.** `[confirmed]` = FBI, Oracle or CISA statement. `[reported]` = named newsroom citing sources. `[claimed]` = the attacker's own statement. Mixing these three is the most common way a security report becomes wrong.

---

### Part 1: CED Framework Analysis (Period 88 — 18 min)

Complete the table using the CED framework. Cite specific LO codes (e.g., 5.1.A, 5.3.B).

| Framework Element | Analysis | CED LO(s) |
|-------------------|----------|-----------|
| **Vulnerability**<br>What was the initial weakness in the NCIC application/data layer? | | |
| **Exploit**<br>How did the attacker move from initial access to database compromise? | | |
| **Impact**<br>Financial, operational, reputational, **public-safety**, systemic | | |
| **Controls That Worked**<br>What limited the damage or enabled detection? | | |
| **Controls That Failed / Were Absent**<br>What should have stopped or detected this at the application/data layer? | | |
| **Root Cause Category**<br>(Check one) ☐ Supply chain / third-party ☐ Insider / compromised credential ☐ Software vulnerability (SQLi, auth bypass, etc.) ☐ Configuration error ☐ Protocol design flaw ☐ **Unknown (not publicly confirmed)** ☐ Other: ________ | | |

> **Important:** If the initial access vector is not publicly confirmed by a primary source (CISA advisory, FBI technical report, court filing), check **☐ Unknown** and write one sentence explaining *why* it's unknown. Do not guess.

---

### Part 2: Data Classification & Access Control Design (Period 88 — 15 min)

The NCIC holds **heterogeneous data types** with wildly different sensitivity. You are the CISO designing the classification and RBAC scheme.

**A. Data Classification (5 min)** — Classify each NCIC data type using the four-level scheme (Public / Internal / Confidential / Restricted). Justify each.

| Data Type | Classification | Justification (1 sentence) | Regulation Triggered |
|-----------|----------------|----------------------------|----------------------|
| Active warrants (open) | | | |
| Fugitive records | | | |
| Missing persons | | | |
| Criminal history (convictions) | | | |
| Stolen property (VIN, serial #s) | | | |
| Protective orders (DV, stalking) | | | |
| NCIC system audit logs | | | |
| Officer query logs (who looked up what) | | | |
| NCIC schema / data dictionary | | | |
| Expired/cleared warrants | | | |

**B. RBAC Design (10 min)** — Define roles and permissions for NCIC access. Principle of Least Privilege required.

| Role | View Warrants | Edit Warrants | View Criminal History | Edit Criminal History | Run Reports | View Audit Logs | Manage Users |
|------|---------------|---------------|----------------------|----------------------|-------------|-----------------|--------------|
| Patrol Officer (street) | | | | | | | |
| Detective (investigations) | | | | | | | |
| Dispatcher (911/communications) | | | | | | | |
| FBI Analyst (intelligence) | | | | | | | |
| State Judge / Magistrate | | | | | | | |
| Public Defender | | | | | | | |
| NCIC System Admin | | | | | | | |
| **Your addition:** __________ | | | | | | | |

**Extension:** One role above has **excessive privileges** — which one, and what specific permission should be removed?

---

### Part 3: WAF Rule Design for NCIC Web Frontend (Period 89 — 15 min)

The NCIC web query interface (used by officers in patrol cars and dispatch) sits behind a WAF. Write **ModSecurity-style rules** to block the following attack patterns observed in the NCIC breach investigation [France 24; CISA advisory TBD].

| Rule # | Attack Pattern to Block | ModSecurity Rule (SecRule VARIABLES "PATTERN" "ACTION") | False Positive Risk (H/M/L) | Mitigation for False Positive |
|--------|------------------------|--------------------------------------------------------|----------------------------|-------------------------------|
| 1 | SQLi: `' OR '1'='1` in any query parameter | | | |
| 2 | SQLi: `UNION SELECT` in any parameter | | | |
| 3 | Directory traversal: `../` or `%2e%2e%2f` in path | | | |
| 4 | XSS: `<script>` or `onerror=` in search/reflected params | | | |
| 5 | Rate limit: >100 queries/min from single **badge/session ID** | | | |
| 6 | Geo-block: queries from non-US/non-allied IPs to `/api/warrants` | | | |

**Discussion (2 min):** The NCIC is accessed by **50,000+ agencies** — federal, state, local, tribal. How does this scale affect WAF rule tuning? (Hint: false positives = officers can't run warrant checks during traffic stops.)

---

### Part 4: Log Analysis — NCIC Database Audit Logs (Period 89 — 13 min)

**Scenario:** You receive a simulated NCIC database audit log (CSV, 500+ lines) covering the 72 hours around the breach. The log format:

```
timestamp,session_id,user_badge,agency,action,table,query_text,rows_returned,status,client_ip,user_agent
```

**Tasks (use Google Sheets — filter, sort, COUNTIF, conditional formatting):**

1. **SQL injection attempts** — Count occurrences of `'`, `UNION SELECT`, `--`, `;` in `query_text`. List top 5 attacker `session_id`s and the `table`s targeted.

2. **Anomalous query volume** — Identify `user_badge`/`agency` combos with >3σ query volume vs. their 7-day baseline. Flag as potential credential theft.

3. **Geolocation mismatch** — Cross-reference `client_ip` against known agency IP ranges (provided). Flag queries from high-risk countries or Tor exit nodes.

4. **Data exfiltration indicators** — Find `SELECT *` or `COUNT(*)` on `warrants`/`criminal_history` tables returning >10,000 rows in a single query.

5. **Timeline reconstruction** — What was the **first** anomalous entry? The **last** before the FBI took the database offline?

6. **One-paragraph incident summary** — Describe the attack chain: initial access → reconnaissance → data access → impact. Map each stage to a CED LO.

---

### Exit Ticket (2 min)

1. **Most surprising takeaway** from this case:
2. **One question** you still have:
3. **Self-assessment:** I can map a real-world database breach to CED framework ☐ Confidently ☐ With some gaps ☐ Need review

---

### Materials Provided (VIEW-only in Google Drive)

- [ ] This worksheet (double-sided)
- [ ] Simulated NCIC audit log CSV (Google Sheet) — 500+ lines with embedded attack chain
- [ ] Agency CIDR allowlist (CSV: `agency,cidr_range`) — 20 sample ranges for geo-mismatch exercise
- [ ] Video clip (France 24, 0:00–1:52) — https://youtu.be/u3egqHWabTQ
- [ ] **Primary-source packet (printed, 1 page):** Oracle Security Alert for CVE-2026-35273 (10 Jun 2026) · CISA KEV entry (12 Jun 2026) · FBI statement on FBIjobs.gov (22 Sep 2026) · Raskin letter to FBI Director Patel (9 Dec 2026, 100,000+ figure and NCIC allegations)

---

### Classroom Assignment

- **Title:** "Current Event Analysis — NCIC/FBI Database Hack"
- **Topic:** Unit Tests (or "Current Event Analysis")
- **Due:** End of Period 89 (paper turn-in)
- **Points:** 0 (formative) or 10 (participation) — teacher choice