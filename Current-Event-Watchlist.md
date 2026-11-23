# Current Event Watchlist

Holding notes for incidents that are **live but scheduled ahead**. Each entry records
which slot is reserved, why that slot, what is already written there, what to re-check
before drafting, and what the draft would displace.

Rule for every entry: **do not draft the student artifact until the re-check date passes.**
The story will have moved, and the numbers that matter at draft time do not exist yet.

---

## Entry 1 — November 2026 third-party compromise wave

**Logged:** 2026-11-20
**Slots:** U4 P18 (Jan 26) · U5 P22 (Mar 16)
**Source that started it:** CBS News segment, Nov 19 (youtu.be/9S1kS0_EgqI) — n0n
ransomware group publishing JPMorgan / Visa / Mastercard customer data.

### What the wave actually is (two intrusions, not seven events)

| Strand | Mechanism | Status |
|---|---|---|
| **Optimizely** — malicious JavaScript in the Web Experimentation platform, served to visitors of ~178 organisations (Zoom, CNN, BBC, HSBC, IKEA, Salesforce, Equifax among them) | Client-side supply chain: third-party script injection. Payload swapped crypto addresses, skimmed card fields, harvested cookies/screenshots, carried an iOS exploit chain | Found 2026-11-16 by Scott Helme (Report URI); corroborated by HudsonRock |
| **n0n** — extortion group; published customer records of JPMorgan Chase, Visa and Mastercard | Third-party provider with privileged access → exfiltration → disclosure after a lapsed 48-hour negotiation deadline | Posted 2026-11-19; first observed as a group 2026-09-21 |

**Do not build anything from the outage strand.** The Microsoft 365 outage (Nov 12–14),
the FAA nationwide ground stop (Nov 13), the AWS/Chase/United/Schwab/Marriott
disruptions, the NSA network outage (Nov 17) and the Apple sign-in failure are
operational failures — a latent gateway defect, a router replacement, an internal
update. No CED object attaches to any of them. Teaching them beside the two real
intrusions is the attribution error the course is supposed to inoculate against.
That contrast is worth 60 seconds of teacher talk, not a lesson.

### Figures — epistemic status as of 2026-11-20

- **[confirmed, company statement]** Visa: entry point was a third-party service provider
  in the Asia-Pacific region; no compromise of Visa's own systems; no card numbers
  exposed. Mastercard: limited data from a subset of cardholders in one benefit program.
- **[reported, not independently verified]** ~16,000 JPMorgan customer records — email,
  phone, Chase account IDs — tied to the invitation-only *Reserve* card.
- **[reported, not independently verified]** 6,000+ Visa premium cardholders (Cybernews).
- **[claimed by the attacker]** the 48-hour negotiation deadline; expired and published.
- **[unverified]** any link between n0n and the Optimizely campaign. Nothing public
  supports one. Do not imply it.

---

## U4 P18 — Jan 26 — "Current Event: Recent Ransomware Attack Analysis"

**Calendar row says:** `📄 Current Event: Recent Ransomware Attack Analysis` —
CED framework, ransom-payment debate.

**⚠️ Conflict to resolve before drafting.** This slot does not exist in
`Unit 4 - Securing Devices/Unit-4-Lesson-Plans.md`. That file is numbered 4.0–4.20 on a
different period map, and periods 70–72 (which land on calendar P16–P18) are written as
a **three-day mini-project: Device Security Hardening Guide**, followed by 4.19 review
and 4.20 test. So the calendar reserves a current-event day where the detailed plans run
mini-project day 3. One of the two is stale. Decide which before writing anything —
drafting against the wrong one wastes the work, and this is the fourth unit in a row
where the calendar has drifted ahead of the detailed plans.

**If the calendar wins, this slot is the cheapest in the course:** the activity is
"teacher-selected recent ransomware incident" with no named case, so swapping in n0n
displaces nothing written.

**Why it fits:** n0n is a ransomware case with the two features that make the unit's
ransom-payment debate teach something — data theft before encryption, and destruction of
backups rather than mere encryption. Maps to 4.1 (malware types, ransomware/wiper
behaviour), 4.3 (backup and recovery as a device/data control), 4.4 (detection,
restore-testing).

**Re-check before drafting (from ~Jan 12):**
- Did any victim confirm scope? A confirmed record count converts the whole case from
  "claimed" to "documented" and changes the activity design.
- Was the third-party provider named? If yes, the case becomes a vendor-risk lesson and
  cross-references Unit 5 P22 directly. If still unnamed, the unnamed vendor *is* the
  lesson — do not fill the gap with speculation.
- Did law enforcement or CISA publish an advisory? That is the citable primary source.
- Was backup destruction confirmed, or is it analyst inference?
- Did any published record get used for fraud? Changes the impact framing.
- Has n0n claimed further victims? The acceleration (first seen late September, ~105
  claimed by mid-November) is the more interesting story if it continues.

**What would be displaced:** a placeholder article choice only — if the calendar row wins
the conflict.

**Open decision:** resolve the calendar/lesson-plan conflict first. Do not assume the
calendar is right because it is the more recent edit.

---

## U5 P22 — Mar 16 — Software Supply Chain Current Event

**Already written.** `Unit 5 - Securing Applications and Data/Unit-5-Lesson-Plans.md`,
section "Current Event — Software Supply Chain & AI-Code Trust (ArtCraft)", calendar P22,
LOs 2.A and 2.D. The period currently runs:

- 10 min — direct instruction on the **SolarWinds** template (trojanized update →
  backdoored app → credential harvesting → multiple victims)
- 15 min — the **ArtCraft** case (AI-built Adobe-replacement, unsigned binaries,
  provenance question) with a risk-register activity
- 10 min — the **🇹🇼 protected TSMC supply-chain FRQ** (scope approved Aug 26)
- plus framing, exit, and transitions

**This is a full period already.** Adding Optimizely as a third case does not fit and
would crowd the protected TSMC half, which must not be touched.

**The only clean integration is a substitution, not an addition:** replace the 10-minute
SolarWinds *walkthrough example* with Optimizely. SolarWinds is functioning as the
generic template there, and Optimizely is a live instance of the same pattern —
compromise of a vendor you trust, delivered through the normal path. Client-side is
also easier for novices to see than a build-system compromise: students can inspect a
third-party script tag in any page's source.

**What that buys:** the template example stays the same length, the ArtCraft centrepiece
and the TSMC FRQ are untouched, and the day gains a case students can check themselves.
The trade is deliberate: SolarWinds is better documented, Optimizely is more current and
more inspectable.

**Alternative slot if P22 is left alone:** 5.5 (P13, Mar 3, Secure SDLC / SAST-DAST) is
the natural home for third-party script governance — SRI, CSP, vendor review, dependency
provenance. A 10-minute supplement there displaces nothing and puts the case where the
control lives. This is the lower-risk option if the period is already tight.

**Re-check before drafting (from ~Mar 2):**
- Did Optimizely publish a post-incident report, and does it name the initial access?
  Without a disclosed mechanism, the case collapses to "vendor got compromised" and 5.5
  cannot ask students to trace the failure.
- Any CVE or CISA advisory issued? That is what makes it citable rather than reported.
- Did any of the 178 organisations confirm card or credential theft? Currently the
  payload capability is documented; victim-level impact largely is not.
- Did a regulator or card network issue guidance on third-party scripts? PCI DSS
  requirement 6.4.3 and 11.6.1 already cover this — check whether anything moved.
- Did the group get attributed, indicted, or named by a vendor report?

**Attribution discipline for both entries:** the ArtCraft half of P22 already models the
right habit — every claim tagged [claimed] or [verified]. Keep that tagging on any
Optimizely copy, and keep the same split on the n0n copy. The confirmed-vs-claimed gap is
the assessable skill, not a caveat to apologise for.

---

## Cross-links

- Optimizely (client-side injection, third-party script trust) → 5.1 injection,
  5.5 secure SDLC and vendor governance, 5.6 detection.
- n0n (third-party privileged access, exfiltration, extortion, backup destruction) →
  4.1, 4.3, 4.4; also 5.2 access control and the third-party risk half of P22.
- If the two turn out to be related, that connection is itself a P22-level lesson. Until
  then, keep them separate in every draft.
