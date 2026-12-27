# Lab 11: Configure a Site-to-Site VPN (IPsec)

**Report:** [Lab11_Site_to_Site_VPN.pdf](./Lab11_Site_to_Site_VPN.pdf)  
**Course:** Network Security  
**Topic:** Cisco IOS Site-to-Site IPsec VPN with EIGRP Routing  

> **⚠️ Educational Lab Note:**  
> This lab was built and verified in an isolated **Cisco Packet Tracer** simulation environment for academic and portfolio documentation purposes. Pre-shared keys used in the lab (e.g., `vpn-cisco123`) are strictly for demonstration—production deployments should use strong, randomly generated secrets or certificate-based authentication.

---

## Overview
This lab demonstrates how to build a multi-router network and establish a **Site-to-Site IPsec VPN tunnel** between two branch routers (**R1** and **R2**) over an untrusted intermediate router (**R3**, acting as the Internet). **EIGRP** provides end-to-end reachability between sites, while **IKE Phase 1 (ISAKMP)** and **IKE Phase 2 (IPsec ESP)** negotiate, authenticate, encrypt, and encapsulate interesting LAN-to-LAN traffic across R3.

---

## Network Topology & Addressing
* **Student ID Calculation:** `N10005351` (last digit = `1`) → `X = 3`, `Y = 4`, `Z = 5`
* **VPN Tunnel Endpoints:** `Madasu_R1` (`10.10.5.1`) ↔ `Madasu_R2` (`20.20.5.1`)
* **Pass-Through Router (No VPN):** `Madasu-R3` (`10.10.5.2` / `20.20.5.2`)

| Device Name | Interface | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **Madasu_R1** | `Gig0/0/0` (LAN) | `192.168.3.1` | `255.255.255.0` (`/24`) | N/A |
| **Madasu_R1** | `Gig0/0/1` (WAN) | `10.10.5.1` | `255.255.255.252` (`/30`) | N/A |
| **Madasu_R2** | `Gig0/0/0` (LAN) | `192.168.4.1` | `255.255.255.0` (`/24`) | N/A |
| **Madasu_R2** | `Gig0/0/1` (WAN) | `20.20.5.1` | `255.255.255.252` (`/30`) | N/A |
| **Madasu-R3** | `Gig0/0/0` | `10.10.5.2` | `255.255.255.252` (`/30`) | N/A |
| **Madasu-R3** | `Gig0/0/1` | `20.20.5.2` | `255.255.255.252` (`/30`) | N/A |
| **PC-A** | `FastEthernet0` | `192.168.3.100` | `255.255.255.0` (`/24`) | `192.168.3.1` |
| **PC-B** | `FastEthernet0` | `192.168.4.100` | `255.255.255.0` (`/24`) | `192.168.4.1` |

---

## Tools & Technologies Used
* **Cisco Packet Tracer** (simulating Cisco 4221 / IOS routers and Windows PCs)
* **Cisco IOS CLI** (`configure terminal`, `router eigrp`, `crypto isakmp`, `crypto ipsec`, `access-list`, `crypto map`)
* **Protocols & Algorithms:**
  * **Routing:** EIGRP (AS `100`, `no auto-summary`)
  * **IKE Phase 1 (ISAKMP):** Policy `24`, Pre-Shared Key (`vpn-cisco123`), `AES-256`, `SHA`, Diffie-Hellman `Group 5`, Lifetime `3600s`
  * **IKE Phase 2 (IPsec):** Transform Set `R1-R2` (`esp-aes 256 esp-sha-hmac`), Tunnel Mode, PFS `Group 5`

---

## What Was Performed

### Part A: Base Network & EIGRP Routing
1. Configured hostnames, interface IP addresses, and `no shutdown` on **Madasu_R1**, **Madasu_R2**, and **Madasu-R3**.
2. Configured **EIGRP AS `100`** on all three routers with explicit router IDs (`1.1.1.1`, `2.2.2.2`, `3.3.3.3`) and wildcard network statements.
3. Assigned static IPv4 addressing and default gateways to **PC-A** (`192.168.3.100`) and **PC-B** (`192.168.4.100`).
4. Verified baseline connectivity by pinging **PC-A ↔ PC-B** (0% packet loss after initial ARP resolution).

### Part B: Site-to-Site IPsec VPN Configuration & Verification
1. **IKE Phase 1 (ISAKMP):** Enabled ISAKMP and configured matching `crypto isakmp policy 24` parameters (`authentication pre-share`, `encryption aes 256`, `hash sha`, `group 5`, `lifetime 3600`) and pre-shared keys (`vpn-cisco123`) pointing to each remote peer.
2. **IKE Phase 2 (IPsec):** Created matching transform set `R1-R2` (`esp-aes 256 esp-sha-hmac`) and set the global SA lifetime to `1800` seconds.
3. **Interesting Traffic (ACL 101):** Defined mirrored extended ACLs specifying LAN-to-LAN traffic to encrypt (`192.168.3.0/24 ↔ 192.168.4.0/24`).
4. **Crypto Map:** Created `MAP-VPN 10 ipsec-isakmp` linking ACL `101`, remote peer IPs, `pfs group5`, transform set `R1-R2`, and SA lifetime, then applied it to `Gig0/0/1` on both **R1** and **R2**.
5. **Verification:**
   * **Router-to-Router Pings (`R1 → R2 Gig0/0/0` & `Gig0/0/1`):** Succeeded, but `show crypto isakmp sa` remained **empty** because router-originated pings did not match ACL `101` (`192.168.3.0/24 → 192.168.4.0/24`).
   * **PC-to-PC Pings (`PC-A ↔ PC-B`):** Matched ACL `101`, triggered IKE Phase 1 (`QM_IDLE` / `ACTIVE` on `R1`), and established active Phase 2 IPsec ESP SAs.
   * **IPsec SA Confirmation (`show crypto ipsec sa`):** Confirmed active Tunnel-mode ESP SAs with mirrored SPIs (`0x3F53535D` and `0xCD75515B`) and non-zero encaps/encrypt (`R1: 7`, `R2: 6`) and decaps/decrypt (`R1: 6`, `R2: 7`) counters.

---

## Core Concepts Mastered
* **Site-to-Site vs. Remote Access VPN:** Connecting entire branch LANs via dedicated gateways (R1/R2) instead of individual client VPN software.
* **IKE Phase 1 vs. Phase 2:** Separating control-plane peer authentication and key exchange (ISAKMP/DH) from data-plane payload encryption (IPsec ESP).
* **Transform Sets & SPIs:** Negotiating matching cryptographic suites (`esp-aes 256 esp-sha-hmac`) and tracking unidirectional security associations with Security Parameter Indexes (SPIs).
* **Interesting Traffic Filtering:** Understanding that IPsec ACLs determine *what to encrypt* (not what to drop)—non-matching traffic passes unencrypted.
* **Verification & Troubleshooting:** Interpreting `show crypto isakmp sa` (`QM_IDLE`) and `show crypto ipsec sa` (encaps/decaps/encrypt/decrypt counters and error metrics).

---

## Key Cisco IOS Verification Commands
```text
show crypto isakmp policy
show crypto isakmp sa
show crypto ipsec sa
show ip route
```