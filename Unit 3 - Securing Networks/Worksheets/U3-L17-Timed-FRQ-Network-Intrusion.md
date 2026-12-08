# U3 L17 — Timed FRQ: Network Intrusion Scenario

**20 minutes · 10 points · closed notes**

Write your answers on this sheet. Two points per part. Answer in complete sentences where the part asks you to explain; a labelled list is acceptable where the part asks you to identify or write rules.

---

## Scenario

A regional clinic group runs three sites on one flat network. Site A holds the electronic health record (EHR) server and the billing server. Sites B and C hold examination-room workstations. All three sites sit on the same /16 with no internal filtering, and staff laptops move between sites on the same wireless network that patients also use.

The IT contractor's report for last month contains four findings:

1. A workstation in an examination room at Site B was making outbound connections to an external IP address on TCP 4444 every 60 seconds, all night, for eleven days.
2. The EHR server logged 340 failed logins for the account `ehr_backup` in one hour, then one success, from a workstation at Site C.
3. The wireless network uses WPA2-PSK with a passphrase that has not changed in four years and is printed on a card at each reception desk.
4. The contractor's NIDS, which taps the Site A internet link only, recorded no alerts during the eleven days.

---

**(a) Identify (2 points).** Name the two attack techniques most clearly evidenced in findings 1 and 2, and state which detail in each finding supports your answer. Label each with its CED objective area.

**(b) Segmentation (2 points).** Explain how segmenting this network would have limited this intrusion. Name the segments you would create and state what the attacker could no longer do after the change.

**(c) Firewall rules (2 points).** Write two rules that would have blocked the observed traffic. For each rule, name the legitimate traffic that must stay permitted.

**(d) Detection (2 points).** Using finding 4, state one signature the NIDS should have had, where the sensor must be placed to see it, and one log source with an alert threshold you would configure.

**(e) Evaluate (2 points).** A colleague proposes blocking all outbound DNS except to the internal resolver, and blocking all outbound traffic on TCP 4444. Evaluate that proposal: what it stops, what it breaks, and what you would change to keep the clinic running.

---

## Scoring checklist

Use this after time is called, before we review as a class. Score your own answer honestly, then a classmate's.

| Part | 2 points | 1 point | 0 points |
|---|---|---|---|
| (a) | Both techniques named with the supporting detail from the finding | One named correctly with detail, or both named without detail | Names only, or wrong techniques |
| (b) | Segments named and the attacker's lost capability stated | Segments named, consequence vague | "Segmentation is more secure" |
| (c) | Two specific rules, each with the retained permit named | One rule correct with its permit | Rules that break clinical access, or no permit named |
| (d) | Signature, sensor placement, log source and threshold all present | One element missing | General "monitor the network" |
| (e) | Names what it stops, what it breaks, and a workable change | Two of the three | Restates the proposal as if it were an answer |
