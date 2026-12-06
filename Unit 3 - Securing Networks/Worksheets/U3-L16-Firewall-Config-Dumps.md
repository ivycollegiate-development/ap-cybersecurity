# Printed Firewall Config Dumps — Misconfiguration Hunt

**Date:** Dec 4 (Fri) — TECH DAY  
**Unit 3 Topic:** 3.4 Firewalls — Types, Rule Sets, Configurations

**Instructions:** Three firewall configurations below. Each contains 4–6 misconfigurations. Identify all issues, cite the pattern from the Rule Examples handout, and propose the fix.

---

## Config 1: Small Business — Cisco ASA 5506-X

```
! ASA Version 9.12(3)
! Running config for SBS-FW01

hostname SBS-FW01
enable password $sha512$5000$... encrypted
names

interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address dhcp

interface GigabitEthernet1/2
 nameif inside
 security-level 100
 ip address 10.0.1.1 255.255.255.0

interface GigabitEthernet1/3
 nameif dmz
 security-level 50
 ip address 10.0.2.1 255.255.255.0

interface GigabitEthernet1/4
 nameif guest
 security-level 25
 ip address 10.0.3.1 255.255.255.0

object network OBJ_INSIDE_SUBNET
 host 10.0.1.0 255.255.255.0
object network OBJ_DMZ_WEB
 host 10.0.2.10
object network OBJ_GUEST_SUBNET
 host 10.0.3.0 255.255.255.0
object network OBJ_ADMIN_PC
 host 192.168.50.5
object network OBJ_COMPROMISED
 host 10.0.1.50
object network OBJ_MALICIOUS_IP
 host 203.0.113.100
object network OBJ_ANY
 any

access-list OUTSIDE_IN extended permit tcp any host 10.0.2.10 eq 80
access-list OUTSIDE_IN extended permit tcp any host 10.0.2.10 eq 443
access-list OUTSIDE_IN extended permit tcp any host 10.0.2.10 eq 22
access-list OUTSIDE_IN extended permit udp any host 10.0.3.10 eq 53
access-list OUTSIDE_IN extended deny ip host 203.0.113.100 any
access-list OUTSIDE_IN extended permit ip any any

access-list INSIDE_OUT extended permit ip 10.0.1.0 255.255.255.0 any
access-list INSIDE_OUT extended permit ip 10.0.3.0 255.255.255.0 any
access-list INSIDE_OUT extended deny ip host 10.0.1.50 any

access-list DMZ_IN extended permit tcp host 10.0.2.10 10.0.1.0 255.255.255.0 eq 80
access-list DMZ_IN extended permit tcp host 10.0.2.10 10.0.1.0 255.255.255.0 eq 443

access-group OUTSIDE_IN in interface outside
access-group INSIDE_OUT in interface inside
access-group DMZ_IN in interface dmz

! Management access
ssh 192.168.50.5 255.255.255.255 inside
ssh 10.0.1.0 255.255.255.0 inside
http server enable
http 10.0.1.0 255.255.255.0 inside
http 10.0.3.0 255.255.255.0 guest

! Logging
logging enable
logging timestamp
logging buffered informational
logging trap informational
logging host inside 10.0.1.100

! NAT
object network OBJ_INSIDE_SUBNET
 nat (inside,outside) dynamic interface
object network OBJ_GUEST_SUBNET
 nat (guest,outside) dynamic interface

! NTP
ntp server 10.0.1.10 source inside prefer

! Crypto (VPN)
crypto ipsec ikev2 ipsec-proposal AES256
 protocol esp encryption aes-256
 protocol esp integrity sha-256
```

---

## Config 2: Enterprise Branch — Palo Alto Networks PA-440 (PAN-OS 10.2)

```
# show config running
# Branch-FW01

deviceconfig
  setting
    hostname Branch-FW01
    timezone Asia/Taipei

network
  interface ethernet1/1
    layer3
      ip 203.0.113.50/29
    zone untrust
  interface ethernet1/2
    layer3
      ip 10.0.1.1/24
    zone trust
  interface ethernet1/3
    layer3
      ip 10.0.2.1/24
    zone dmz
  interface ethernet1/4
    layer3
      ip 10.0.3.1/24
    zone guest

  virtual-router default
    interface [ ethernet1/1 ethernet1/2 ethernet1/3 ethernet1/4 ]
    routing-table
      ip static-route 0.0.0.0/0 next-hop 203.0.113.49

policies
  rulebase
    security
      rules
        - name: Allow-Web-to-DMZ
          action: allow
          from: [ trust ]
          to: [ dmz ]
          source: [ 10.0.1.0/24 ]
          destination: [ 10.0.2.10 ]
          application: [ web-browsing, ssl ]
          service: application-default
          log-setting: Log-Forwarding
          profile-setting:
            virus: best-practice
            spyware: best-practice
            vulnerability: best-practice

        - name: Allow-Admin-SSH
          action: allow
          from: [ trust ]
          to: [ dmz ]
          source: [ 192.168.50.5 ]
          destination: [ 10.0.2.10 ]
          application: [ ssh ]
          service: application-default
          log-setting: Log-Forwarding

        - name: Block-Compromised-Host
          action: deny
          from: [ trust ]
          to: [ any ]
          source: [ 10.0.1.50 ]
          destination: [ any ]
          application: [ any ]
          service: [ any ]
          log-setting: Log-Forwarding

        - name: Allow-Guest-Internet
          action: allow
          from: [ guest ]
          to: [ untrust ]
          source: [ 10.0.3.0/24 ]
          destination: [ any ]
          application: [ web-browsing, ssl, dns ]
          service: application-default
          log-setting: Log-Forwarding

        - name: Allow-DNS-Internal
          action: allow
          from: [ trust, guest ]
          to: [ dmz ]
          source: [ any ]
          destination: [ 10.0.3.10 ]
          application: [ dns ]
          service: application-default

        - name: Allow-All-Internal
          action: allow
          from: [ trust ]
          to: [ dmz, trust ]
          source: [ any ]
          destination: [ any ]
          application: [ any ]
          service: [ any ]
          log-setting: Log-Forwarding

        - name: Deny-Malicious-IP
          action: deny
          from: [ any ]
          to: [ untrust ]
          source: [ any ]
          destination: [ 203.0.113.100 ]
          application: [ any ]
          service: [ any ]
          log-setting: Log-Forwarding

        - name: Cleanup-Deny
          action: deny
          from: [ any ]
          to: [ any ]
          source: [ any ]
          destination: [ any ]
          application: [ any ]
          service: [ any ]
          log-setting: Log-Forwarding

  nat
    rules
      - name: Inside-to-Internet
        from: [ trust ]
        to: [ untrust ]
        source: [ 10.0.1.0/24 ]
        destination: [ any ]
        source-translation:
          dynamic-ip-and-port:
            interface-address:
              ethernet1/1:
                ip: 203.0.113.50

      - name: Guest-to-Internet
        from: [ guest ]
        to: [ untrust ]
        source: [ 10.0.3.0/24 ]
        destination: [ any ]
        source-translation:
          dynamic-ip-and-port:
            interface-address:
              ethernet1/1:
                ip: 203.0.113.50

  pbf
    rules: []

profiles
  log-forwarding
    Log-Forwarding
      syslog: [ Syslog-Server ]
      email: [ Critical-Alerts ]

deviceconfig
  system
    ntp
      primary-ntp-server: 10.0.1.10
    management
      ssh: permit
      https: permit
      snmp: permit
```

---

## Config 3: Cloud VPC Firewall — AWS Security Groups + NACLs (Terraform)

```hcl
# VPC Firewall Configuration
# Region: ap-northeast-1 (Tokyo)

# Security Group: Web Tier (attached to ALB + Web EC2)
resource "aws_security_group" "web_tier" {
  name        = "sg-web-tier"
  description = "Web tier - ALB and web servers"
  vpc_id      = aws_vpc.main.id

  # Inbound: HTTPS from anywhere (ALB health checks + users)
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS from internet"
  }

  # Inbound: HTTP from anywhere (redirect to HTTPS)
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTP from internet"
  }

  # Inbound: SSH from admin CIDR (BASTION ONLY - but misconfigured!)
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]  # ENTIRE RFC1918 - too broad!
    description = "SSH from admin network"
  }

  # Inbound: All traffic from same SG (web-to-web)
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "-1"
    self        = true
    description = "All traffic within SG"
  }

  # Outbound: Allow all (DEFAULT - but explicit here)
  egress {
    from_port   = 0
    to_port     = 65535
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    description = "All outbound"
  }
}

# Security Group: App Tier (internal API servers)
resource "aws_security_group" "app_tier" {
  name        = "sg-app-tier"
  description = "App tier - internal APIs"
  vpc_id      = aws_vpc.main.id

  # Inbound: API from web tier only
  ingress {
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.web_tier.id]
    description     = "API from web tier"
  }

  # Inbound: SSH from admin CIDR (same overbroad issue)
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
    description = "SSH from admin network"
  }

  # Outbound: All outbound (allows data exfil!)
  egress {
    from_port   = 0
    to_port     = 65535
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Security Group: Database Tier (RDS)
resource "aws_security_group" "db_tier" {
  name        = "sg-db-tier"
  description = "Database tier - RDS PostgreSQL"
  vpc_id      = aws_vpc.main.id

  # Inbound: PostgreSQL from app tier
  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [aws_security_group.app_tier.id]
    description     = "PostgreSQL from app tier"
  }

  # Inbound: SSH from admin (RDS doesn't support SSH but SG allows it)
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
    description = "SSH from admin network"
  }

  # Outbound: All outbound
  egress {
    from_port   = 0
    to_port     = 65535
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# NACL: Public Subnet (Web Tier)
resource "aws_network_acl" "public_nacl" {
  vpc_id = aws_vpc.main.id

  # Inbound rules (stateless!)
  ingress {
    rule_number = 100
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "0.0.0.0/0"
    from_port   = 80
    to_port     = 80
  }
  ingress {
    rule_number = 110
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "0.0.0.0/0"
    from_port   = 443
    to_port     = 443
  }
  ingress {
    rule_number = 120
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "10.0.0.0/8"
    from_port   = 22
    to_port     = 22
  }
  # Ephemeral ports for return traffic
  ingress {
    rule_number = 130
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "0.0.0.0/0"
    from_port   = 1024
    to_port     = 65535
  }

  # Outbound rules (stateless!)
  egress {
    rule_number = 100
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "0.0.0.0/0"
    from_port   = 0
    to_port     = 65535
  }

  # Default deny at 32767 (implicit)
}

# NACL: Private Subnet (App + DB)
resource "aws_network_acl" "private_nacl" {
  vpc_id = aws_vpc.main.id

  ingress {
    rule_number = 100
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "10.0.1.0/24"
    from_port   = 8080
    to_port     = 8080
  }
  ingress {
    rule_number = 110
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "10.0.2.0/24"
    from_port   = 5432
    to_port     = 5432
  }
  ingress {
    rule_number = 120
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "10.0.0.0/8"
    from_port   = 22
    to_port     = 22
  }
  ingress {
    rule_number = 130
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "0.0.0.0/0"
    from_port   = 1024
    to_port     = 65535
  }

  egress {
    rule_number = 100
    protocol    = "tcp"
    rule_action = "allow"
    cidr_block  = "0.0.0.0/0"
    from_port   = 0
    to_port     = 65535
  }
}
```

---

## Analysis Worksheet (Use This Format)

| Config # | Issue # | Location (Rule/Line) | Misconfiguration Pattern | Severity (H/M/L) | Proposed Fix |
|----------|---------|----------------------|--------------------------|------------------|--------------|
| 1 | 1 | ASA: `access-list OUTSIDE_IN permit tcp any host 10.0.2.10 eq 22` | SSH open to 0.0.0.0/0 | H | Restrict source to admin host 192.168.50.5 |
| 1 | 2 | | | | |
| ... | | | | | |

---

## Patterns to Hunt For (from Rule Examples Handout)

- ☐ Allow Any → Any before specific denies
- ☐ SSH/RDP open to 0.0.0.0/0 or overbroad CIDR
- ☐ No logging on deny rules
- ☐ Duplicate/shadowed rules
- ☐ Rules with `any` source AND `any` dest
- ☐ Missing outbound restrictions (data exfil path)
- ☐ Implicit deny not documented/visible
- ☐ Overbroad CIDR (e.g., 10.0.0.0/8 for admin access)
- ☐ Stateless NACL missing return-traffic rules (ephemeral ports)
- ☐ Security Group allowing SSH to DB tier (RDS doesn't use SSH)
- ☐ Self-referencing SG with all protocols/ports (too broad)
- ☐ Management access (HTTP/SSH/SNMP) open to entire internal subnet

---

*Reference: CED 3.4.A (Firewall types), 3.4.B (Rule sets), 3.4.C (Configurations)*