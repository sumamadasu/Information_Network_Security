# Lab 7: Network Security with Splunk Monitoring

- **Lab Report:** [Network_Security_with_Splunk_Monitoring.pdf](./Network_Security_with_Splunk_Monitoring.pdf)
- **Environment:** VMware Workstation (`WinSer22VM5351` running Windows Server 2022 DC/DHCP/DNS, `Win10VM5351`, `UbuntuVM-5351` running Splunk Enterprise)
- **Repository:** `Information_Network_Security`

## Overview
This lab covers deploying a Windows Server 2022 Active Directory Domain Controller (`CSAI.local`) and DHCP/DNS services, joining Windows 10 and Ubuntu clients to the domain, deploying Splunk Enterprise on Ubuntu for centralized SIEM log aggregation, forwarding Windows event logs via a Universal Forwarder over TCP `9997`, and building alerts/dashboards to detect failed logon attempts (`EventCode 4625`).

## Concepts Mastered
- **Active Directory & Centralized Identity:** Promoting Windows Server 2022 to a domain controller for `CSAI.local` and integrating Windows and Linux clients (`realm` / `sssd` / Kerberos) for unified authentication.
- **DHCP & Reservations:** Configuring IPv4 scopes (`192.168.1.100-192.168.1.200`), DNS/gateway/domain options, and a MAC-based reservation (`192.168.1.20` for Ubuntu).
- **Centralized Log Management (SIEM):** Routing endpoint telemetry (`Application`, `Security`, `System`) from Universal Forwarders into a dedicated `windows` Splunk index.
- **Detection Engineering & Visualization:** Querying Windows Security event codes (`4625`, `4648`, `4672`), saving a `Failed_Login_Attempts` alert, and building a column-chart `Security Events Dashboard`.
- **Operational Troubleshooting:** Resolving Splunk's `minFreeSpace` disk-threshold block (`server.conf`), creating a missing `inputs.conf`, provisioning the `windows` index, and accounting for VM clock drift.

## Tools & Environment Used
- **Virtualization:** VMware Workstation
- **Identity & Infrastructure:** Windows Server 2022 (AD DS, DNS, DHCP), Windows 10 (`Win10VM5351`), Ubuntu (`UbuntuVM-5351`)
- **Monitoring & CLI Tools:** Splunk Enterprise, Splunk Universal Forwarder (`inputs.conf`, TCP `9997`), `Test-NetConnection`, `ipconfig`, `ip a`, `realm`, `ufw`

## Core Tasks Performed
1. **Part 1 — Domain Controller & DHCP:** Installed AD DS and DHCP on `WinSer22VM5351`, promoted the `CSAI.local` forest, verified DNS resolution, and configured scope options plus Ubuntu's `192.168.1.20` reservation.
2. **Part 2 — Domain Integration:** Switched `Win10VM5351` and `UbuntuVM-5351` to DHCP, joined both to `CSAI.local`, and verified membership via `ipconfig /all`, `ip a`, and `realm list`.
3. **Part 3 — Splunk & Universal Forwarder:** Installed Splunk Enterprise on Ubuntu, opened ports `8000` and `9997`, configured forwarding and `inputs.conf` on Windows, and validated connectivity with `Test-NetConnection` (`TcpTestSucceeded: True`).
4. **Part 4 — Log Verification:** Adjusted `minFreeSpace` in `server.conf`, created the `windows` index, restarted `splunkd`, and confirmed ingested events under `index="windows"`.
5. **Part 5 — Alerts, Dashboards & Simulation:** Created the `Failed_Login_Attempts` alert and `Security Events Dashboard`, triggered failed logons on Windows 10, and verified `EventCode 4625` events and dashboard counts.
