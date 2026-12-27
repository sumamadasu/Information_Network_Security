# Lab 3: Layer 2 Network Attacks and Defensive Mitigations

- **Lab Report:** [Layer2_Network_Attacks_Defenses.pdf](./Layer2_Network_Attacks_Defenses.pdf)
- **Environment:** VMware Workstation (`kaliVM-5351`, `WinSer22VM5351`, `Win10VM5351`, `Metasploitable2-Linux`, `UbuntuVM-5351`) and Cisco Packet Tracer (Catalyst 2960 switches `S1` and `S2`)
- **Repository:** `Information_Network_Security`

## Overview
This lab explores offensive Layer 2 and transport-layer attacks on a corporate LAN segment—DHCP starvation, rogue DHCP leasing, ARP poisoning, and TCP SYN flooding—followed by Cisco IOS switch hardening in Packet Tracer to mitigate those threats.

## Concepts Mastered
- **DHCP Starvation & Rogue DHCP:** Exhausting a DHCP scope with spoofed MAC addresses and observing how unauthorized DHCP servers distribute malicious gateways, DNS, and domain suffixes.
- **ARP Poisoning & Cache Integrity:** Sending bidirectional gratuitous/spoofed ARP replies and inspecting host ARP tables before and after cache flushes.
- **Transport-Layer SYN Flooding:** Measuring baseline vs. flooded CPU and virtual NIC utilization during TCP SYN DoS traffic.
- **Switch Layer 2 Defense Synthesis:** Enabling DHCP snooping, Dynamic ARP Inspection (DAI), port security (`maximum 2`, `restrict`, sticky MAC), `switchport mode access` + `switchport nonegotiate`, BPDU Guard, `no cdp run`, and SSH-only VTY access.

## Tools & Environment Used
- **Virtualization & Endpoints:** VMware Workstation (`kaliVM-5351`, `WinSer22VM5351` running AD DS/DHCP, `Win10VM5351`)
- **Offensive & Network Tools:** `nmap` (`-sU -p 67 --open`, `-O`), `dhcpig`, `dnsmasq`, `arpspoof`, `hping3`
- **Switch Hardening (Cisco Packet Tracer):** Catalyst 2960 IOS CLI (`ip dhcp snooping`, `ip arp inspection vlan 1`, port security, BPDU Guard, `no cdp run`, SSH/RSA)

## Core Tasks Performed
1. **DHCP Starvation:** Scanned `192.168.1.0/24` for UDP/67, ran `sudo dhcpig -i eth1`, and verified `dead...` lease exhaustion in Windows Server 2022 DHCP.
2. **Rogue DHCP Server:** Installed and ran `dnsmasq` on `eth1` (`192.168.1.200-192.168.1.210`, gateway/DNS `192.168.1.102`, `Hacking.com`), confirming `Win10VM5351` received `192.168.1.204` before renewing back to `192.168.1.101`.
3. **ARP Poisoning:** Ran `arpspoof` bidirectionally between `192.168.1.101` and `192.168.1.1`; after `arp -d *`, the client retained its original hardware bindings (`00-0c-29-a4-26-ca` and `00-0c-29-d5-c2-ce`) with ping timeouts.
4. **DoS Flood Analysis:** Recorded baseline CPU (~6–7%) on `Win10VM5351` and ran `sudo hping3 -S -p 80 --flood 192.168.1.101`, raising CPU utilization to ~49%.
5. **Cisco Switch Mitigations:** Configured DHCP snooping, trusted ports (`Gig0/2` on `S1`/`S2`, `Fa0/24` on `S2`), DAI on VLAN 1, port security, BPDU Guard, `no cdp run`, and SSH (`humber.local`) on `S1` and `S2`.
