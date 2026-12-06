# Firewall Rule Examples — Handout

**Date:** Dec 4 (Fri) — TECH DAY  
**Unit 3 Topic:** 3.4 Firewalls — Types, Rule Sets, Configurations

---

## Rule Syntax Reference

### Generic Format (Vendor-Neutral)
```
ACTION  SOURCE          DESTINATION     PORT/PROTO   LOG  COMMENT
allow   10.0.1.0/24     10.0.2.10       tcp 80,443   yes  Web to DMZ
deny    10.0.1.50       any             any          yes  Block compromised host
```

### Cisco ASA / ASA-X (Classic CLI)
```
access-list OUTSIDE_IN extended permit tcp 10.0.1.0 255.255.255.0 host 10.0.2.10 eq 80
access-list OUTSIDE_IN extended permit tcp 10.0.1.0 255.255.255.0 host 10.0.2.10 eq 443
access-list OUTSIDE_IN extended deny   ip   10.0.1.50 255.255.255.255 any
access-group OUTSIDE_IN in interface outside
```

### Cisco FTD / Firepower (Modern)
```
# Via FMC GUI or REST API — same logic, object-based
access-rule: "Web-to-DMZ"
  action: ALLOW
  source: obj_Staff_Subnet (10.0.1.0/24)
  destination: obj_DMZ_Web (10.0.2.10)
  port: obj_HTTP_HTTPS (tcp/80,443)
  logging: ON
```

### Palo Alto Networks (PAN-OS)
```
rule "Web-to-DMZ"
  action allow
  from zone-trust
  to zone-dmz
  source 10.0.1.0/24
  destination 10.0.2.10
  application web-browsing
  service application-default
  log-setting Log-Forwarding
  profile-setting virus Spyware Vulnerability
```

### iptables / nftables (Linux Host Firewall)
```bash
# iptables (legacy)
iptables -A FORWARD -s 10.0.1.0/24 -d 10.0.2.10 -p tcp -m multiport --dports 80,443 -j ACCEPT
iptables -A FORWARD -s 10.0.1.50 -j DROP

# nftables (modern)
nft add rule ip filter forward ip saddr 10.0.1.0/24 ip daddr 10.0.2.10 tcp dport {80,443} accept
nft add rule ip filter forward ip saddr 10.0.1.50 drop
```

### Windows Defender Firewall (PowerShell)
```powershell
New-NetFirewallRule -DisplayName "Web-to-DMZ" -Direction Outbound `
  -RemoteAddress 10.0.2.10 -Protocol TCP -LocalPort 80,443 -Action Allow `
  -Profile Domain,Private -Enabled True

New-NetFirewallRule -DisplayName "Block-Compromised" -Direction Outbound `
  -RemoteAddress Any -LocalAddress 10.0.1.50 -Action Block -Enabled True
```

---

## Rule Categories & Patterns

| Category | Purpose | Typical Position |
|----------|---------|------------------|
| **Management/HA** | Allow firewall mgmt, HA sync, logging | Very top (before any deny) |
| **Explicit Deny (Bad Actors)** | Block known malicious IPs, compromised hosts | High — specific denies before broad allows |
| **Admin/Privileged Access** | SSH, RDP, API from jump boxes | High — specific source + dest + port |
| **Business Applications** | App-specific allows (web, DB, DNS) | Middle — ordered by specificity |
| **User Internet Access** | General web, cloud services | Lower — broader source/dest |
| **Infrastructure Services** | NTP, DNS, syslog, monitoring | Lower — often broad but specific ports |
| **Implicit Deny** | Drop everything else | **Always last** (built-in on all platforms) |

---

## Specificity Ordering Rule

**Most specific rule FIRST. General rules LAST.**

Specificity hierarchy (high → low):
1. Single host IP + single port + single protocol
2. Single host IP + port range
3. Subnet + single port
4. Subnet + port range
5. Any IP + single port
6. Any IP + port range
7. Any Any Any (implicit deny)

**Example — Correct Order:**
```
1. deny   10.0.1.50       any         any       # Specific host block (highest)
2. allow  192.168.50.5    10.0.2.10   tcp 22    # Specific admin host
3. allow  10.0.1.0/24     10.0.2.10   tcp 80,443 # Subnet to specific server
4. deny   10.0.1.0/24     10.0.2.0/24 any       # Subnet to subnet block
5. allow  10.0.1.0/24     203.0.113.0/24 tcp 80,443 # Subnet to external
6. deny   any             203.0.113.100 any      # Specific external IP block
7. allow  10.0.1.0/24     10.0.3.0/24   udp 53   # Subnet DNS
8. allow  any             any             any      # Implicit deny (built-in)
```

---

## Common Misconfiguration Patterns

| Pattern | Why It's Wrong | Fix |
|---------|----------------|-----|
| **Allow Any → Any before specific denies** | Specific deny never reached | Move specific denies above broad allows |
| **SSH/RDP open to 0.0.0.0/0** | Brute-force magnet | Restrict to jump host / bastion / VPN |
| **No logging on deny rules** | No visibility into blocked attacks | Enable log on all deny + critical allows |
| **Duplicate/shadowed rules** | Waste CPU, confusion | Audit with `show access-list | include shadow` (ASA) or policy analyzer (PAN) |
| **Rules with `any` source AND `any` dest** | Effectively "allow all" | Scope at least one side |
| **Outbound rules missing** | Data exfiltration path | Default-deny outbound; explicit allows only |
| **No implicit deny documented** | Assumption gaps | Always label Rule 999: `deny any any any` |

---

## Quick Reference: Rule Anatomy

```
┌─────────────────────────────────────────────────────────────────────┐
│  PRIORITY  │  ACTION  │  SOURCE        │  DESTINATION  │  SERVICE  │
├────────────┼──────────┼────────────────┼───────────────┼───────────┤
│     1      │  deny    │  10.0.1.50/32  │  any          │  any      │
│     2      │  allow   │  192.168.50.5  │  10.0.2.10    │  tcp/22   │
│     3      │  allow   │  10.0.1.0/24   │  10.0.2.10    │  tcp/80,443│
│   ...      │   ...    │      ...       │     ...       │    ...    │
│    999     │  deny    │  any           │  any          │  any      │  ← IMPLICIT
└─────────────────────────────────────────────────────────────────────┘
```

**Key Fields:**
- **Priority/Sequence** — Processing order (1 = first match)
- **Action** — allow / deny / drop / reject (drop = silent, reject = ICMP/RST)
- **Source/Dest** — CIDR, host, group, zone, FQDN, geo
- **Service** — Protocol + port(s), or application (PAN), or service object (FTD)
- **Logging** — On/Off, log profile, severity
- **Profile/Inspection** — IPS, AV, SSL decrypt, URL filtering (next-gen only)

---

## For Today's Activity

Use this handout for **Activity 2: Find the Misconfigurations**. The ruleset you'll analyze contains several of the patterns above. Identify each issue, cite the pattern name from the table, and propose the fix.

---
*Reference: CED 3.4.A (Firewall types), 3.4.B (Rule sets), 3.4.C (Configurations)*