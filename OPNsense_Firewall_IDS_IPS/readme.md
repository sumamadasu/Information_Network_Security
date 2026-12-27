# Lab 9: Firewall, IDS, and IPS (OPNsense)

- **Lab Report:** [OPNsense_Firewall_IDS_IPS.pdf](./OPNsense_Firewall_IDS_IPS.pdf)
- **Environment:** VMware Workstation (`OPNsenseVM5351` running OPNsense 26.7 amd64, `Win10VM5351`, `kaliVM-5351`), WAN (`em0` / NAT DHCP), `LAN` (`em1` / `192.168.1.0/24`), `OPT1` (`em2` / `192.168.2.0/24`)
- **Repository:** `Information_Network_Security`

## Overview
This lab covers deploying and administering an OPNsense firewall in a multi-segment virtualized network, configuring Kea DHCPv4 scopes and reservations, enforcing firewall rules and live log auditing, simulating TCP SYN/fragmented DoS traffic from Kali Linux, and enabling Suricata-based IDS/IPS detection on OPNsense.

## Concepts Mastered
- **Network Segmentation & Interface Mapping:** Mapping virtual adapters (`em0`/`em1`/`em2`) to WAN, LAN (`192.168.1.1/24`), and OPT1 (`192.168.2.1/24`) boundaries.
- **DHCPv4 & Static Reservations:** Configuring Kea DHCPv4 subnets (`192.168.1.100-192.168.1.200` and `192.168.2.100-192.168.2.200`), DNS/gateway options, and a reservation for `Win10VM5351` (`192.168.1.3`).
- **Stateful Firewall Rules & Log Auditing:** Filtering traffic across segments, validating ICMP reachability, testing HTTP vs. HTTPS behavior, and inspecting `Firewall: Log Files: Live View`.
- **DoS Mechanics & Packet Analysis:** Measuring baseline vs. under-load Windows 10 CPU/network performance and observing spoofed/fragmented `hping3` traffic in Wireshark.
- **IDS/IPS Signature Detection:** Enabling Netmap (IPS) mode, promiscuous mode, and Aho-Corasick pattern matching with Emerging Threats (`ET open`) rulesets.

## Tools & Environment Used
- **Firewall / IDS-IPS:** OPNsense 26.7 (amd64), `os-vmware`, Kea DHCPv4, Intrusion Detection (Suricata/Netmap)
- **Endpoints:** Windows 10 VM (`Win10VM5351`), Kali Linux VM (`kaliVM-5351`)
- **CLI & Analysis Tools:** `nmap`, `hping3`, Wireshark, `ipconfig`, `ifconfig`, `nmcli`

## Core Tasks Performed
1. **Part 1 — OPNsense Deployment:** Configured `OPNsenseVM5351` interfaces, accessed the web GUI (`https://192.168.1.1`), checked firmware/plugins (`os-vmware`), and verified outbound connectivity (`ping google.com`).
2. **Part 2 — DHCP & Cross-Subnet ICMP:** Configured Kea DHCPv4 pools, `LAN-A.COM`/`LAN-B.COM` options, and static reservation `192.168.1.3`; verified leases on Windows 10 and Kali (`192.168.2.100`) and added ICMP rules so inter-subnet pings succeeded.
3. **Part 3 — Firewall Policy Verification:** Tested HTTP (`http://www.vulnweb.com` blocked) vs. HTTPS (`https://humber.ca` reachable) and reviewed live firewall logs.
4. **Part 4 — DoS Simulation & IDS/IPS:** Captured baseline Task Manager metrics, ran `nmap` and `hping3` flood tests (including `--rand-source` and large payloads), inspected fragmented/spoofed packets in Wireshark, and enabled IDS/IPS rules (`attempted-dos` alerts populated).

