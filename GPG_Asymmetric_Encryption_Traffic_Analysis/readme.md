# Lab 4: Securing Network Communication with Asymmetric Encryption and Traffic Analysis

- **Lab Report:** [GPG_Asymmetric_Encryption_Traffic_Analysis.pdf](./GPG_Asymmetric_Encryption_Traffic_Analysis.pdf)
- **Environment:** VMware Workstation (`Win10VM5351`, `UbuntuVM-5351`, `kaliVM-5351`, plus `WinSer22VM5351` for DHCP/subnet support)
- **Repository:** `Information_Network_Security`

## Overview
This lab demonstrates why cleartext network transfers are vulnerable to interception and how asymmetric cryptography with GnuPG (GPG) restores confidentiality, sender authenticity, and file integrity. It walks through sniffing unencrypted Netcat traffic on Kali Linux, generating and exchanging 2048-bit RSA key pairs, transferring encrypted `.gpg` files, and verifying detached ASCII-armored signatures.

## Concepts Mastered
- **Cleartext Interception Risk:** Why unencrypted TCP transfers (such as raw Netcat streams) expose payloads to packet capture and man-in-the-middle inspection.
- **Asymmetric Key Management:** Generating 2048-bit RSA key pairs, exporting ASCII-armored public keys (`.asc`), transferring public keys safely, and importing them into peer keyrings while keeping private keys local.
- **Confidentiality & Ciphertext Verification:** Encrypting files to the recipient's public key (`plaintext.txt.gpg`) so intercepted payloads appear as non-printable/invalid characters without the matching private key.
- **Authenticity & Integrity (Digital Signatures):** Creating detached signatures (`gpg --detach-sign --armor`) and verifying origin/tampering with `gpg --verify`.

## Tools & Environment Used
- **Endpoints & Network:** Windows 10 (`Win10VM5351`), Ubuntu (`UbuntuVM-5351`), Kali Linux (`kaliVM-5351`), Windows Server 2022 (`WinSer22VM5351`)
- **Networking & Capture:** Ncat / Netcat (`nc`, `ncat.exe`), Wireshark (`tcp.port == 1234`, `tcp.port == 9876`), `ipconfig`, `ifconfig`, `ping`
- **Cryptography:** GnuPG (`gpg` 2.5.18 on Windows, `gnupg` 2.4.8 on Ubuntu)

## Core Tasks Performed
1. **Part 1 — Cleartext Transfer & Sniffing:** Verified connectivity across the `192.168.1.0/24` / `192.168.241.0/24` lab segments, checked Ncat versions, and analyzed unencrypted TCP port `1234` traffic in Wireshark.
2. **Part 2 — GPG Key Generation & Exchange:** Generated 2048-bit RSA keys on Ubuntu and Windows 10, exported `.asc` public keys, transferred them over Ncat (`4321` / `5432`), and imported them into both keyrings.
3. **Part 3 — Encrypted Transfer & Decryption:** Encrypted `plaintext.txt` for `suma (2)` (`F8844BF4880127A2`), sent `plaintext.txt.gpg` over port `9876` while capturing `tcp.port == 9876` in Wireshark, and decrypted it on Ubuntu to `decrypted.txt` (`Suma-N10005351`).
4. **Part 4 — Detached Signatures & Verification:** Generated `plaintext.txt.asc` with `gpg --detach-sign --armor`, transferred the file and signature separately, and validated them with `gpg --verify`.
