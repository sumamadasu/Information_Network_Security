# Lab 10: Configuring ASA Basic Settings and Firewall Using CLI

- **Lab Report:** [ASA_Basic_Firewall.pdf](./ASA_Basic_Firewall.pdf)
- **Environment:** Cisco Packet Tracer (ISR 1941 routers, Catalyst 2960 switches, ASA 5505 running ASA 8.4(2) / ASDM 6.4(5), `Server0`, `PC0`, `PC1`)
- **Repository:** `Information_Network_Security`

## Overview
This lab covers baseline Layer 3 routing across edge/transit routers (`R1`, `R2`, `R3`) and end-to-end firewall configuration on a Cisco ASA 5505 (`ASA0`). It demonstrates VLAN-based security zones (`inside` = 100, `dmz` = 70, `outside` = 0), dynamic PAT for outbound traffic, ICMP inspection via MPF, local AAA/SSH management, static NAT for a DMZ server, and inbound ACL filtering.

## Concepts Mastered
- **ASA 5505 Switch-Virtual Architecture:** Physical ports (`Ethernet0/0`–`Ethernet0/7`) map to logical SVIs (`Vlan1`, `Vlan2`, `Vlan3`) rather than direct routed IP assignments.
- **Security Levels & Directional Flow:** Higher security levels reach lower levels by default; lower-to-higher traffic requires explicit policy/ACLs, and Base license VLAN 3 isolation uses `no forward interface vlan 1`.
- **Object NAT & PAT:** Auto NAT (`object network INSIDE-NET` with `nat (inside,outside) dynamic interface`) translates internal subnets to the outside interface IP (`209.165.200.226`).
- **MPF & Stateful Inspection:** Modifying `policy-map global_policy` (`class inspection_default` → `inspect icmp`) allows stateful ICMP echo replies.
- **Management Hardening & DMZ Publishing:** RSA key generation, local AAA SSH authentication, static NAT (`192.168.2.3` → `209.165.200.227`), and `OUTSIDE-DMZ` inbound ACL enforcement.

## Core Tasks Performed
1. **Part 1 — Routers, Switches & Hosts:** Assigned IPv4 addresses on `R1`/`R2`/`R3`, configured `S1`/`S2`/`S3`, enabled SSH/RSA keys on `R1`, and verified external-to-edge reachability from `PC1` to `209.165.200.225`.
2. **Part 2 — ASA Hardware & Reset Audit:** Checked `show version`, `show file system`, and `show flash` (`asa842-k8.bin`; no ASDM binary present in this Packet Tracer image), then erased and reloaded via setup prompts.
3. **Part 3 — Zones & Connectivity:** Configured `CCNAS-ASA`, `Vlan1` (`192.168.1.1/24`), `Vlan2` (`209.165.200.226/29`), switchport mappings, and negative testing from `PC1`.
4. **Part 4 — Routing, PAT & MPF:** Added `route outside 0.0.0.0 0.0.0.0 209.165.200.225`, `INSIDE-NET` PAT, `show nat`/`show xlate` checks, and `inspect icmp` + `service-policy global_policy global`.
5. **Part 5 — DHCP, AAA & SSH:** Documented the 32-address DHCP pool limit (`192.168.1.5-192.168.1.36`), configured user `suma` and `aaa authentication ssh console LOCAL`, and verified SSH sessions.
6. **Part 6 — DMZ, Static NAT & ACLs:** Built `Vlan3` (`192.168.2.1/24`, `no forward interface vlan 1`), mapped `dmz-server`, applied `OUTSIDE-DMZ` inbound on `outside`, and validated reachability/isolation (`R2` loopback, `PC1`, `PC0`, and `Server0`).

