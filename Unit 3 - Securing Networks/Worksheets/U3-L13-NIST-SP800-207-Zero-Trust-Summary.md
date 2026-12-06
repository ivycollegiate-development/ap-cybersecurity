# NIST SP 800-207: Zero Trust Architecture — Summary Handout

**Date:** Dec 3 (Thu) — PAPER DAY  
**Unit 3 Topic:** 3.3 Network Segmentation — Zero Trust Architecture

---

## What Is NIST SP 800-207?

NIST Special Publication 800-207 ("Zero Trust Architecture") is the U.S. federal government's authoritative framework for implementing Zero Trust. Published August 2020, it defines **what Zero Trust is**, **core principles**, **logical components**, and **deployment scenarios**. It is vendor-neutral and maps directly to CED 3.3.C (Zero Trust Architecture principles).

---

## Core Zero Trust Principles (from SP 800-207 §2)

| Principle | Definition | Contrast with Castle-and-Moat |
|-----------|------------|-------------------------------|
| **Never Trust, Always Verify** | No implicit trust based on network location. Every request authenticated, authorized, encrypted. | Castle-and-moat trusts everything inside the perimeter. |
| **Continuous Verification** | Trust is re-evaluated continuously — not just at login. Session, device health, behavior all monitored. | Perimeter model verifies once at the gate. |
| **Least Privilege** | Minimum access needed for the task. Just-in-time (JIT), just-enough-access (JEA). | Internal users often get broad subnet/VLAN access. |
| **Microsegmentation** | Segmentation down to workload/device level, not just network zones. Each segment has its own policy. | Traditional segmentation = VLANs + firewall zones (coarse). |
| **Assume Breach** | Design as if attacker is already inside. Limit blast radius, detect lateral movement fast. | Castle-and-moat assumes perimeter keeps attackers out. |

---

## Logical Components (SP 800-207 §3)

```
┌─────────────────────────────────────────────────────────────┐
│                    POLICY ENGINE (PE)                       │
│  • Policy Decision Point (PDP) — decides allow/deny        │
│  • Policy Enforcement Point (PEP) — enforces decisions     │
│  • Policy Information Point (PIP) — sources context data   │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
       ┌────────────┐  ┌────────────┐  ┌────────────┐
       │  SUBJECT   │  │  RESOURCE  │  │  POLICY    │
       │  (user,    │  │  (data,    │  │  ADMIN     │
       │   device,  │  │   app,     │  │  (policy   │
       │   service) │  │   service) │  │   author)  │
       └────────────┘  └────────────┘  └────────────┘
```

**Key Insight:** The **Policy Engine** is the brain. It receives requests from subjects via PEPs, consults PIPs (threat intel, device health, IDP), and returns allow/deny decisions. No direct subject→resource path exists without PE approval.

---

## Three Zero Trust Deployment Models (SP 800-207 §4)

| Model | Description | Best For |
|-------|-------------|----------|
| **Enhanced Identity Governance** | Identity-centric; MFA, device trust, conditional access. Network still mostly flat. | Cloud-first orgs, SaaS-heavy. |
| **Microsegmentation** | Network segmented to workload level; SDN/host-based firewalls enforce east-west policy. | Data centers, hybrid, OT/IT convergence. |
| **Software-Defined Perimeter (SDP)** | Dynamic, per-session encrypted tunnels. Resources invisible until authorized. | High-security, remote work, critical infra. |

**Most orgs combine models** — e.g., identity governance + microsegmentation for critical apps.

---

## Zero Trust vs. Castle-and-Moat: Quick Comparison

| Dimension | Castle-and-Moat | Zero Trust |
|-----------|-----------------|------------|
| **Trust boundary** | Network perimeter (firewall) | Identity + device + context |
| **Internal traffic** | Implicitly trusted | Explicitly verified |
| **Segmentation** | VLANs, DMZ, few zones | Microsegmentation (per workload) |
| **Access model** | Role-based, static | Attribute-based, dynamic (ABAC) |
| **Breach assumption** | "Perimeter holds" | "Attacker is inside" |
| **Visibility** | North-south (perimeter) | East-west + north-south |
| **Response time** | Hours/days (SIEM correlation) | Seconds (continuous evaluation) |

---

## Mapping to CED 3.3.C

| CED LO | SP 800-207 Alignment |
|--------|----------------------|
| 3.3.C Explain zero trust architecture principles | §2 Core Principles, §3 Logical Components |
| 3.3.A Explain segmentation concepts | §4.2 Microsegmentation model |
| 3.3.B Design a segmented network | §4 Deployment scenarios, §5.2 Data flows |

---

## Key Takeaways for Today's Activity

1. **Zero Trust is not a product** — it's an architecture philosophy implemented through policy engines, PEPs, and continuous context gathering.

2. **The Policy Engine is the control plane** — every access decision flows through it. No "trusted internal network" bypass.

3. **Microsegmentation ≠ VLANs** — VLANs are coarse (subnet-level). Microsegmentation is fine-grained (workload/process-level), often host-based.

4. **Assume Breach changes everything** — you design detection and containment *first*, not as an afterthought.

5. **ICA's current state** (from U3 L11): perimeter firewall, trusted internal VLANs, limited device health checks = **classic castle-and-moat**. Today's scorecard identifies the gaps.

---

## References

- NIST SP 800-207: https://csrc.nist.gov/publications/detail/sp/800-207/final
- NIST Zero Trust Architecture page: https://www.nist.gov/ccrc/nist-zero-trust-architecture
- CISA Zero Trust Maturity Model: https://www.cisa.gov/zero-trust-maturity-model