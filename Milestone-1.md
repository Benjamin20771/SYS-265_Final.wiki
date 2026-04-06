# Milestone 1 — Foundation

**Team**: Benjamin, Thomas, Jacob  
**Domain**: `goose.local`  
**Status**: Complete

---

## Overview

Milestone 1 established the foundational infrastructure for the Duck, Duck, Goose environment.
This included setting up the GitHub repository and wiki, configuring the pfSense firewall and
routing, standing up redundant Active Directory domain controllers (DC1 + DC2) under the
`goose.local` forest, creating domain users and security groups, and domain joining both
workstations (w1-duck and w2-duck). All Windows and Linux machines were onboarded using
interactive automation scripts maintained in the repository's `Scripts/` folder.

---

## Tasks Completed

### GitHub Setup

**Responsible**: Jacob

1. Created and organized the repository structure, including the `Scripts/` folder and `README.md`
2. Built out the full wiki, including the Home page, all machine sub-pages (DC1, DC2, FW1, MGMT1, WS1, WS2, IP Table, RVTM), and this Milestone page — all using consistent templates
3. Set up GitHub Milestones (Milestone 1, 2, and 3) to align with project deliverables

**Verification**: Wiki is publicly accessible at https://github.com/Benjamin20771/SYS-265_Final/wiki — all pages load correctly with consistent formatting and structure.

---

### Project Board, Issues & Labels

**Responsible**: Thomas

1. Set up and maintained the GitHub Project board to track work across all milestones, accessible at https://github.com/users/Benjamin20771/projects/3
2. Created and managed issues, assigning them to team members and tagging them against the appropriate milestones
3. Created 9 custom labels to categorize issues beyond GitHub defaults: `Ansible`, `DHCP`, `Domain`, `Github`, `Milestone 1`, `Milestone 2`, `Milestone 3(final milestone)`, `Recording`, and `To Do`

**Verification**: Project board reflects current task status. Issues are labeled and assigned, and milestone issue counts (1 open in M1, 5 in M2, 14 in M3) reflect project scope accurately.

---

### Routing / FW1

**Responsible**: Benjamin

1. Configured the pfSense WAN interface on the `10.0.17.0/24` network (IP: `10.0.17.175`) with a fixed gateway of `10.0.17.2`
2. Configured the LAN interface at `172.16.1.2`, establishing the `172.16.1.0/24` internal subnet for `goose.local`
3. Disabled "Block Bogon Networks" and "Block Private Networks" on the WAN interface, and verified NAT and LAN allow rules were functioning

**Verification**: Routing confirmed working between LAN (`172.16.1.0/24`) and WAN (`10.0.17.0/24`). All LAN machines can reach external resources through FW1.

---

### Redundant ADDS (DC1 + DC2)

**Responsible**: Benjamin

**DC1 (dc1-duck — 172.16.1.12)**

1. Ran `Windows_Setup.ps1` — an interactive onboarding script that configured the static IP (`172.16.1.12/24`, gateway `172.16.1.2`), set the hostname to `dc1-duck`, configured DNS to point to itself (`127.0.0.1`), and enabled Windows Firewall with RDP, WinRM, and ICMP rules
2. Ran `AD-Setup.ps1` — the script auto-detected no existing domain and took the DC1 promotion path: installed the AD DS role, created the `goose.local` forest with NetBIOS name `GOOSE`, and promoted DC1 as the PDC Emulator with DNS integrated

**DC2 (dc2-duck — 172.16.1.13)**

1. Ran sysprep manually to resolve a cloned SID issue before setup:
```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /reboot /oobe
```
2. Ran `Windows_Setup.ps1` — configured static IP (`172.16.1.13/24`), hostname `dc2-duck`, DNS pointed to DC1 (`172.16.1.12`), and enabled Firewall/WinRM/RDP
3. Ran `AD-Setup.ps1` — the script auto-detected the existing `goose.local` domain via PDC discovery and took the DC2 promotion path, joining as an additional domain controller and replicating from DC1

**Verification**: Both DCs are online and replicating. `AD-Setup.ps1` includes a built-in replication check using `Get-ADReplicationPartnerMetadata` and `repadmin /syncall`, which confirmed a healthy replication partnership between dc1-duck and dc2-duck.

---

### Domain Users

**Responsible**: Benjamin

Domain accounts were created on DC1 via `AD-Setup.ps1` and enabled manually:

1. `goose` — Domain Admin account, member of the `linux-admins` security group
2. `duck` — Standard domain user account  
3. `linux-admins` — AD security group for Linux machine administration

Accounts were enabled and passwords set with:
```powershell
Set-ADAccountPassword -Identity "goose" -Reset -NewPassword (ConvertTo-SecureString "PASSWORD" -AsPlainText -Force)
Set-ADAccountPassword -Identity "duck" -Reset -NewPassword (ConvertTo-SecureString "PASSWORD" -AsPlainText -Force)
Enable-ADAccount -Identity "goose"
Enable-ADAccount -Identity "duck"
```

**Verification**: Both accounts authenticate successfully from domain-joined machines.

---

### WS1 and WS2 Domain Join

**Responsible**: Benjamin

**W1 (w1-duck — 172.16.1.100)**

1. Ran `Windows_Setup.ps1` — configured static IP (`172.16.1.100/24`), hostname `w1-duck`, DNS pointed to both DCs, and enabled Firewall/WinRM/RDP
2. Domain join failed in the script due to the network profile being set to Public; fixed manually:
```powershell
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```
3. Domain joined manually after fix:
```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

**W2 (w2-duck — 172.16.1.101)**

1. Ran `Windows_Setup.ps1` — configured static IP (`172.16.1.101/24`), hostname `w2-duck`, DNS pointed to both DCs, and enabled Firewall/WinRM/RDP
2. Domain joined manually:
```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

> Note: Static IPs on both workstations are temporary — DHCP will be configured in Milestone 2.

**Verification**: Both w1-duck and w2-duck appear in Active Directory Computers under `goose.local` and can authenticate with domain credentials.

---

## Issues Encountered

| Issue | How It Was Resolved |
|---|---|
| DC2 had duplicate SID from cloning | Ran `sysprep.exe /generalize /reboot /oobe` manually before running setup scripts |
| MGMT1 domain join failed | `goose` account was disabled by default; manually ran `Enable-ADAccount -Identity "goose"` on DC1, then re-ran domain join |
| W1 domain join failed in `Windows_Setup.ps1` | Network profile was Public, blocking domain trust; fixed with `Set-NetConnectionProfile -NetworkCategory Private`, then joined manually |
| DFS1 and DFS2 had duplicate SIDs from cloning | Ran sysprep manually on both, then set static IPs and hostnames via PowerShell before domain joining |

---

## Milestone 1 Demonstration

**Recording**: Completed ✅

---

*Duck, Duck, Goose — Benjamin, Thomas, Jacob*