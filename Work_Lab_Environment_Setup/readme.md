# Lab 1: Setting up Work Lab Environment

- **Lab Report:** [Work_Lab_Environment_Setup.pdf](./Work_Lab_Environment_Setup.pdf)
- **Environment:** VMware Workstation Pro (`WinSer22VM5351`, `Win10VM5351`, `kaliVM-5351`, `Metasploitable2-Linux`, `UbuntuVM-5351`), custom Host-only switch `VMnet19` (`192.168.1.0/24`), plus NAT (`VMnet8`)
- **Repository:** `Information_Network_Security`

## Overview
This foundational lab provisions and networks the multi-OS virtualized security lab used across subsequent network security and penetration testing exercises. It configures a custom private subnet (`VMnet19`), sets up Windows Server 2022 with static IPv4/DNS and DHCPv4 scope distribution, validates client leases across Windows, Linux, and Metasploitable hosts, and verifies ICMP reachability.

## Concepts Mastered
- **Virtual Network Segmentation:** Separating internal lab traffic onto a private host-only network (`VMnet19`, `192.168.1.0/24`) while using dual-homed NAT adapters selectively for updates and package installation.
- **DHCPv4 & DNS Foundations:** Configuring a static server address (`192.168.1.254`), DHCP scope (`192.168.1.100–192.168.1.200`), gateway (`192.168.1.1`), and domain suffix (`CSAI5500.COM`).
- **Host-Based Firewall Diagnostics:** Allowing ICMPv4 Echo Requests (`File and Printer Sharing (Echo Request - ICMPv4-In)`) so ping tests succeed without weakening subnet routing.
- **Environment Isolation:** Keeping intentionally vulnerable targets (such as Metasploitable2) inside an isolated lab network.

## Tools & Environment Used
- **Hypervisor:** VMware Workstation Pro (Virtual Network Editor)
- **Operating Systems:** Windows Server 2022 (`WinSer22VM5351`), Windows 10 (`Win10VM5351`), Kali Linux (`kaliVM-5351`), Metasploitable2 Linux (`Metasploitable2-Linux`), Ubuntu (`UbuntuVM-5351`)
- **Utilities & Commands:** DHCP Server role, `ipconfig /all`, `dhclient`, `apt-get`, `terminator`, `net-tools` (`ifconfig`), `ping`

## Core Tasks Performed
1. **Virtual Switch & Server Setup:** Created `VMnet19` (`192.168.1.0/24`, DHCP disabled), configured `WinSer22VM5351` with static IP `192.168.1.254`, and created the `CSAI5500.COM` DHCP scope (`192.168.1.100–192.168.1.200`).
2. **Client Provisioning & Leases:** Attached `Win10VM5351`, `Metasploitable2-Linux`, `kaliVM-5351`, and `UbuntuVM-5351` to `VMnet19` and verified DHCP leases (`192.168.1.101` on Windows 10, `192.168.1.100` on Metasploitable, `192.168.1.104` on Ubuntu).
3. **Package & Terminal Setup:** Updated Linux repositories over NAT, installed `terminator` on Kali and `net-tools` on Ubuntu, and adjusted Windows Defender Firewall for ICMP diagnostics.
4. **Connectivity Verification:** Confirmed pings from Ubuntu to `192.168.1.254` and from Kali to `WinSer22VM5351`, `Win10VM5351` (command shown as `192.168.1.101` with output referencing `192.168.1.254`), `Metasploitable2-Linux`, and `UbuntuVM-5351`.
