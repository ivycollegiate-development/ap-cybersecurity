# U4 L12: GITHUB LAB — Host IDS (Wazuh Rule Writing) (Jan 22, Fri — TECH DAY)

**⚡ HW Quiz (5 min):** 3 MCQ on HIDS vs NIDS, log sources, false positive reduction.

**Learning Objectives:**
- 4.4.A Explain host-based intrusion detection systems (HIDS)
- 4.4.B Configure log collection and rule-based detection
- 4.4.C Analyze detection efficacy (true/false positive rates)
- 4.4.D Tune rules to reduce alert fatigue

**Materials:** Repo: `ivycollegiate-development/apcyber-u4-host-ids-lab` (Wazuh agent pre-installed on VM, `src/replay_attack.py`, `rules/local_rules.xml` template), `verify.py` (`--install` + `--test`, 6 checks), paper fallback `paper-fallback.md`

---

## Activities

1. **Concept primer (8 min):** HIDS = agent on host, monitors logs/FIM/processes/network. Wazuh architecture: agent → manager → indexer → dashboard. Rule structure: `<rule id>` + `<if_sid>` (parent rule) + `<field>` (PCRE2) + `<description>` + `<mitre><id>` + `level` (0-15). Key SIDs: 2900 (FIM), 3100 (network), 5500 (process). False positive tuning: correlate multiple fields, narrow scope, adjust level.

2. **Lab — write 3 detection rules (30 min):** Students edit `rules/local_rules.xml` to detect the MediaTek supply-chain attack:
   | # | Behavior | MITRE | Key Indicators | Suggested SID |
   |---|----------|-------|----------------|---------------|
   | 1 | Persistence via systemd user service | T1501.001 | File create in `~/.config/systemd/user/*.service` | 2900 (FIM) |
   | 2 | SSH key exfiltration via DNS | T1048.003 | `dig`/`nslookup`/`curl` to `*.exfil.*` domains | 3100 (net) |
   | 3 | Compiler output modification | T1553.002 | Build artifact in `/opt/mediatek/build/*.bin` modified post-compile | 2900 (FIM) |

   Steps:
   - `sudo python3 verify.py --install` (copies rules, restarts wazuh-agent)
   - `python3 src/replay_attack.py` (runs baseline + 3 attacks with realistic timing)
   - `sleep 10` (log processing)
   - `python3 verify.py --test` (checks: each rule fires on attack, ≤2 total fires = no excessive FP)

3. **Report & tuning (7 min):** Write `IDS_REPORT.md` with: rule logic, false positive analysis, tuning notes for each rule.

**Homework (due Sun 11:59 PM — Monday Jan 25 quiz):** Finish lab. Pre-read 4.4 Detecting Attacks.

**Differentiation / ELL support:** Paper fallback (`paper-fallback.md`) provides rule-writing exercises with XML templates. Students fill in PCRE2 patterns and MITRE IDs without running Wazuh.

---

## Appendix — Attack Replay Details (TEACHER ONLY)

**Script:** `src/replay_attack.py` runs 4 phases:
1. **Baseline (benign):** Creates `~/notes.txt`, DNS query to github.com, normal build artifact `/opt/mediatek/build/normal_firmware.bin` — should NOT trigger rules
2. **Behavior 1 (T1501.001):** Creates `~/.config/systemd/user/build-sync-<random>.service`, runs `systemctl --user enable` — triggers FIM (sid 2900)
3. **Behavior 2 (T1048.003):** Reads `~/.ssh/id_rsa` and `id_ed25519`, runs `dig` queries to `<chunk>.exfil.c2.example.com` — triggers network (sid 3100)
4. **Behavior 3 (T1553.002):** Creates `/opt/mediatek/build/modem_firmware_<random>.bin`, modifies it post-"compile" (injects `BACKDOOR_INJECTED` at offset 512) — triggers FIM (sid 2900)

**Expected student rules (reference):**
```xml
<!-- Rule 1: Systemd user service -->
<rule id="100001" level="10">
  <if_sid>2900</if_sid>
  <field name="file" type="pcre2">^/home/[^/]+/\.config/systemd/user/.*\.service$</field>
  <description>AP Cyber U4 Lab: Suspicious systemd user service created (T1501.001)</description>
  <mitre><id>T1501.001</id></mitre>
</rule>

<!-- Rule 2: SSH key exfil via DNS -->
<rule id="100002" level="12">
  <if_sid>3100</if_sid>
  <field name="process" type="pcre2">^(dig|nslookup|curl|wget)$</field>
  <field name="destination" type="pcre2">.*\.exfil\..*</field>
  <description>AP Cyber U4 Lab: SSH key exfiltration via DNS (T1048.003)</description>
  <mitre><id>T1048.003</id></mitre>
</rule>

<!-- Rule 3: Build artifact tampering -->
<rule id="100003" level="14">
  <if_sid>2900</if_sid>
  <field name="file" type="pcre2">^/opt/mediatek/build/.*\.(bin|elf|hex)$</field>
  <description>AP Cyber U4 Lab: Build artifact modified post-compilation (T1553.002)</description>
  <mitre><id>T1553.002</id></mitre>
</rule>
```

**Level rationale:** 10 (persistence), 12 (exfil = data loss), 14 (supply chain = high impact).

**Verifier checks (6 total):**
- Rules file has IDs 100001, 100002, 100003 + all three MITRE tags
- Rule 100001 fires ≥1 on attack, ≤2 total (baseline + attack)
- Rule 100002 fires ≥1 on attack, ≤2 total
- Rule 100003 fires ≥1 on attack, ≤2 total

**Expected student errors:**
- Missing MITRE tags
- PCRE2 too broad (catches baseline) or too narrow (misses attack)
- Wrong SID (e.g., using 3100 for file creation)
- Not running `--install` before replay
- Forgetting `sudo` for `--install`

---

## Assessment Notes

- **Grading focus:** All 6 verification checks pass. Report: clear rule logic, honest FP analysis, practical tuning.
- **Common Core:** Lab infrastructure — Wazuh agent pre-installed on VM, agent config frozen, only rules file editable.
- **Paper fallback:** `paper-fallback.md` carries rule-writing exercises with XML templates; students write PCRE2 patterns and explain choices.