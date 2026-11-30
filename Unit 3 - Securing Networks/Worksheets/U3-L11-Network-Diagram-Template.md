# U3 L11: Network Segmentation — Diagram Template

AP Cybersecurity — Unit 3: Securing Networks    Name: ______________    Date: Dec 1 (Tue) — PAPER DAY

CED Topic: 3.3 Network Segmentation — VLANs, Subnets, DMZs

## Instructions

Use this template for the in-class activity. Sketch the segmentation for the small business scenario, then complete the water utility variant. Every blank is yours to fill — no completed design is provided.

## Part 1: Small Business Network Diagram

**Scenario:** A small business runs a web server and an email server reachable from the internet, an internal file server, 20 employee PCs, 10 IoT cameras, and guest Wi-Fi.

**Your design must show:**
- A DMZ for the public servers
- A DMZ separated from the internal LAN by a firewall
- Separate VLANs for Staff, IoT, and Guest
- Firewalls between segments
- Every VLAN ID, subnet, and firewall rule direction labeled

**Sketch your design in the template below.** Fill the blanks and add arrows for traffic direction.

```
┌──────────────────────────────────────────────────┐
│  INTERNET                                        │
└────────────────────────┬─────────────────────────┘
                         │
                  ┌──────▼──────┐
                  │  FIREWALL   │   rule: ______________
                  └──────┬──────┘
        ┌────────────────┼────────────────┐
   ┌────▼─────┐   ┌──────▼─────┐   ┌──────▼─────┐
   │   DMZ    │   │   STAFF    │   │   GUEST    │
   │VLAN ____ │   │VLAN ____   │   │VLAN ____   │
   │subnet ___│   │subnet ___  │   │subnet ___  │
   │web, mail │   │20 PCs      │   │Wi-Fi       │
   └────┬─────┘   └──────┬─────┘   └────────────┘
        │                │
        │          ┌─────▼─────┐
        │          │  INTERNAL │
        │          │ FILE SRV  │
        │          │VLAN _____ │
        │          └─────┬─────┘
        │                │
        │          ┌─────▼─────┐
        └──────────│    IoT    │
                   │VLAN _____ │
                   │internet?  │
                   └───────────┘
```

**Subnet Assignments (fill in):**

| VLAN | Name | Subnet (CIDR) | Gateway IP | DHCP Range |
|------|------|---------------|------------|------------|
| ____ | DMZ | ______________ | ______________ | N/A (static) |
| ____ | Staff | ______________ | ______________ | ______________ |
| ____ | Guest | ______________ | ______________ | ______________ |
| ____ | Internal File | ______________ | ______________ | N/A (static) |
| ____ | IoT | ______________ | ______________ | ______________ |

**Key Firewall Rules (source → dest, port, action):**

| # | Source | Dest | Port | Action | Why |
|---|--------|------|------|--------|-----|
| 1 | Internet | DMZ Web | 80/443 | ______________ | ______________ |
| 2 | Internet | DMZ Email | 25/587 | ______________ | ______________ |
| 3 | DMZ | Internet | Any | ______________ | ______________ |
| 4 | Staff | DMZ | 80/443 | ______________ | ______________ |
| 5 | Staff | Internal File | 445/SMB | ______________ | ______________ |
| 6 | Staff | IoT | Any | ______________ | ______________ |
| 7 | Guest | Any Internal | Any | ______________ | ______________ |
| 8 | IoT | Internet | Any | ______________ | ______________ |
| 9 | Any | Any | Any | ______________ | ______________ |

## Part 2: Water Utility Variant (Extension)

**Add these to your diagram:**
- SCADA controller (chemical dosing)
- Chemical dosing pumps
- Water quality monitor
- Operator workstation

**Where do they go? Explain your placement.**

| OT Component | VLAN | Internet Route? | Why? |
|--------------|------|-----------------|------|
| SCADA Controller | ______________ | ______________ | ______________ |
| Chemical Dosing Pumps | ______________ | ______________ | ______________ |
| Water Quality Monitor | ______________ | ______________ | ______________ |
| Operator Workstation | ______________ | ______________ | ______________ |

**Discussion Question:** *Why would a water utility have chemical controllers on the internet at all? What business pressure leads to this?*

## Part 3: Zero Trust Preview (U3 L13)

**Looking at your diagram above, identify:**

| Control | Castle-and-Moat (Perimeter) | Zero Trust (Per-Device) |
|---------|-----------------------------|-------------------------|
| Network boundary | Firewall at internet edge | ______________ |
| Internal trust | Trusted internal network | ______________ |
| Device authentication | None (IP-based) | ______________ |
| Microsegmentation | VLANs only | ______________ |
| Encryption | TLS at edge only | ______________ |
| Continuous verification | No | ______________ |

## Homework (due 11:59 PM)

**Complete the diagram if unfinished.** Answer: *"How does segmentation limit the damage from a compromised IoT device?"*

**Read the provided 1-page CED excerpt on segmentation and Zero Trust.**
