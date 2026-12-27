# Lab 5: User Authentication & Brute Force Attack with Hydra

- **Lab Report:** [SMB_Brute_Force_Hydra_Defense.pdf](./SMB_Brute_Force_Hydra_Defense.pdf)
- **Environment:** VMware Workstation (`WinSer22VM5351` running Windows Server 2022 AD DS/SMB, `KaliVM5351`, plus lab VMs `Win10VM5351`, `UbuntuVM-5351`, `OPNsenseVM5351`)
- **Repository:** `Information_Network_Security`

## Overview
This lab demonstrates Active Directory and SMB exposure in a controlled Windows Server 2022 environment, executes a credential brute-force test against SMB (TCP 445) from Kali Linux using THC-Hydra, configures a domain-wide account lockout policy via Group Policy, and validates lockout enforcement and packet-level signatures using Event Viewer and Wireshark.

## Concepts Mastered
- **Active Directory & OU Delegation:** Promoting `csai.local`, organizing domain accounts under `Lab_Users`, and scoping file-share permissions (`Read/Write`).
- **SMB Attack Surface & Brute-Force Mechanics:** Why enterprise SMB services are vulnerable to automated password guessing without rate limiting, and how Hydra probes target accounts across parallel threads.
- **Account Lockout Defenses:** Configuring `Default Domain Policy` thresholds (3 invalid attempts, 15-minute lockout duration, 15-minute counter reset) and forcing immediate policy updates via `gpupdate /force`.
- **Forensic & Traffic Validation:** Correlating lockout triggers (`Event ID 4740`) in Windows Security logs with `smb || nbns` captures (`STATUS_LOGON_FAILURE` exchanges) in Wireshark.

## Tools & Environment Used
- **Domain Controller:** Windows Server 2022 (`WinSer22VM5351`, `csai.local`, `dsa.msc`, `gpmc.msc`, PowerShell `New-NetFirewallRule`, `gpupdate /force`, Event Viewer)
- **Attacker / Analysis:** Kali Linux (`KaliVM5351`), THC-Hydra (`-L`, `-P`, `-V`, `-t 4`), custom wordlists (`usernames.txt`, `passwords.txt`, `badpass.txt`), Wireshark (`smb || nbns`)

## Core Tasks Performed
1. **Part 1 — Domain Controller & SMB Setup:** Configured `csai.local`, created the `Lab_Users` OU and `admin`/`Suma` accounts, shared a folder on `C:\`, and allowed inbound TCP 445 in Windows Firewall.
2. **Part 2 — Brute-Force Testing:** Built custom wordlists and ran Hydra against `smb://192.168.1.254`, observing valid credential matches (`Madasu:Password1!` and `admin:Password1!`) during initial testing.
3. **Part 3 — Group Policy Lockout:** Updated `Default Domain Policy` account lockout settings to 3 invalid attempts / 15-minute lockout and applied them with `gpupdate /force`.
4. **Part 4 — Validation & Packet Analysis:** Confirmed `Event ID 4740` account lockouts in Event Viewer (`admin` and `Madasu`) and inspected repeated `Session Setup AndX Request` / `STATUS_LOGON_FAILURE` SMB traffic in Wireshark.
