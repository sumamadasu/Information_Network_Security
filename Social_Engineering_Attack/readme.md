# Lab 6: Real-World Social Engineering Attack Lab

- **Lab Report:** [Social_Engineering_Attack.pdf](./Social_Engineering_Attack.pdf)
- **Environment:** VMware Workstation (`kaliVM-5351`, `Win10VM5351`, `WinSer22VM5351`)
- **Repository:** `Information_Network_Security`

## Overview
This lab simulates offensive social engineering and client-side exploitation workflows in a controlled VMware lab environment. It covers credential harvesting via website cloning, phishing email delivery workflows in the Social-Engineer Toolkit (SET), reverse TCP Meterpreter payload delivery over HTTP, and privilege escalation/post-exploitation concepts.

## Concepts Mastered
- **Credential Harvesting & Spoofing:** Hosting cloned login templates and replicating target portals to observe how HTTP `POST` parameters are captured.
- **Phishing Mechanics & Email Controls:** Understanding single-recipient and mass-mailer templates, SMTP authentication constraints, and defensive controls (SPF, DKIM, DMARC, awareness training, secure gateways).
- **Reverse Shells & Privilege Boundaries:** Generating `windows/meterpreter/reverse_tcp` payloads, handling egress/AV constraints, and understanding why SAM dumps and `getsystem` require elevated/SYSTEM context.
- **Local Privilege Escalation & Post-Exploitation:** Enumerating local vectors (`local_exploit_suggester`, UAC bypass modules) and analyzing telemetry/surveillance capabilities (`keyscan_start`, `keyscan_dump`, `screenshare`, `arp`, `netstat`, `getproxy`).
- **Defense-in-Depth:** Applying MFA, URL-bound password managers, DNS filtering, EDR, least privilege, and egress filtering.

## Tools & Environment Used
- **Attacker Machine:** Kali Linux (`kaliVM-5351`) running SET v8.1.3 and Metasploit Framework (`msf6`, v6.4.116-dev)
- **Target / Lab VMs:** Windows 10 (`Win10VM5351`), Windows Server 2022 (`WinSer22VM5351`)
- **Delivery & Utilities:** Python HTTP server (`python -m http.server`), browser/SMTP relay workflows

## Core Tasks Performed
1. **Part I — Credential Harvester Attack:** Launched SET credential harvester using the Google web template (`192.168.241.131`) and tested Site Cloner (`http://testphp.vulnweb.com/login.php`), observing captured `POST` fields from `192.168.241.129`.
2. **Part II — Phishing via Mass Email:** Walked through SET Mass Mailer menus and predefined templates (`Urgent Security Updates` / `New Update`); noted Gmail SMTP authentication failure (`bytes-like object is required, not 'str'` / password error) during the test run.
3. **Part III — Payload, Listener & Escalation:** Generated `payload.exe` (`windows/meterpreter/reverse_tcp` on `192.168.241.131:5432`), served it via Python HTTP, worked through session stability/AV/handler observations, explored `bypassuac` and `local_exploit_suggester`, and documented defensive mitigations.

