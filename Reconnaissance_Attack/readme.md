# Lab 2: Reconnaissance Attack

- **Lab Report:** [Reconnaissance_Attack.pdf](./Reconnaissance_Attack.pdf)
- **Environment:** VMware Workstation (`kaliVM-5351`, `WinSer22VM5351`, `Win10VM5351`, `Metasploitable2-Linux`, `UbuntuVM-5351`)
- **Repository:** `Information_Network_Security`

## Overview
This lab covers passive and active reconnaissance techniques in a controlled virtualized environment. It pairs open-source intelligence (OSINT) gathering against `humber.ca` with ARP-based live host discovery, port scanning, OS fingerprinting, and service/version detection against lab targets (`WinSer22VM5351` and `Metasploitable2-Linux`), plus an analysis of attacker vs. defender implications and ethics.

## Concepts Mastered
- **Passive Reconnaissance (OSINT):** Collecting registrar, nameserver, DNS, subdomain, and public contact information without sending direct probes to the target domain.
- **Active Reconnaissance:** Interacting directly with network segments and hosts via ARP discovery, TCP port sweeps, TCP/IP stack fingerprinting, and banner/version probing.
- **Attack Surface vs. Defensive Auditing:** Using discovered subdomains, open ports, and legacy software versions (e.g., `vsftpd 2.3.4`, `OpenSSH 4.7p1`, `Apache httpd 2.2.8`, plaintext Telnet) to prioritize patching and hardening.
- **Ethical & Legal Boundaries:** Scoping active scanning strictly to authorized lab environments to avoid legal violations, alert fatigue, or accidental service disruption.

## Tools & Environment Used
- **Attacker / Scanning VM:** Kali Linux (`kaliVM-5351`)
- **Lab Targets:** Windows Server 2022 (`WinSer22VM5351`), Metasploitable2 Linux (`Metasploitable2-Linux`), Windows 10 (`Win10VM5351`), Ubuntu (`UbuntuVM-5351`)
- **Reconnaissance CLI Tools:** `whois`, `nslookup`, `theHarvester` (v4.10.1), `netdiscover`, `nmap` (v7.98: `-p`, `-O`, `-sV`), `ip a`

## Core Tasks Performed
1. **Part 1 — Passive Reconnaissance (`humber.ca`):** Queried WHOIS and DNS records (`nslookup`), and ran `theHarvester -d humber.ca -l 500 -b duckduckgo` after Google search scraping was blocked, identifying `cplhelp@humber.ca` and six subdomains (including `learn.humber.ca`, `library.humber.ca`, and career portals).
2. **Part 2 — Live Host Discovery:** Ran `netdiscover` across `192.168.241.0/24` and `eth1` (`192.168.1.0/24`) to map active IP/MAC addresses and VMware vendor entries.
3. **Part 3 — OS Fingerprinting & Port/Service Enumeration:** Executed `sudo nmap -O 192.168.241.130` (Windows Server 2022 guess), `nmap -p 1-1000 192.168.1.100`, `sudo nmap -O 192.168.1.100` (Linux x86_64 fingerprint), and `nmap -sV 192.168.1.100` to enumerate open ports and vulnerable service banners.
4. **Part 4 — Analysis & Ethics:** Documented attacker vs. defender takeaways and ethical/operational risks of active scanning.
