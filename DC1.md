# DC1-DUCK — Primary Domain Controller 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | DC1-DUCK |
| Role | Primary Domain Controller (ADDS + DNS) |
| OS | Windows Server 2022 Standard Evaluation |
| OS Version | 10.0.20348 |
| IP Address | 172.16.1.12/24 |
| Gateway | 172.16.1.2 |
| DNS | 127.0.0.1 (self) |
| Domain | goose.local |


---

## Configuration Steps

### Initial Setup
1. Ran `Windows_Setup.ps1` from the team GitHub repo
2. Set static IP to `172.16.1.12`
3. Renamed hostname to `dc1-duck`
4. Pointed DNS to self (`127.0.0.1`)
5. Enabled Windows Firewall, WinRM, and RDP via setup script

### Active Directory Promotion
1. Ran `AD-Setup.ps1` to promote dc1-duck as the first domain controller
2. Created the `goose.local` AD forest
3. NetBIOS domain name set to `GOOSE`

### Domain Accounts Created on DC1

| Account | Type | Groups | Notes |
|---|---|---|---|
| goose | Domain Admin | Domain Admins, linux-admins | Used for management and Ansible |
| duck | Standard User | Domain Users | Standard domain account |
| linux-admins | Security Group | — | Grants sudo on domain-joined Linux hosts |

### Password Reset Commands

```powershell
Set-ADAccountPassword -Identity "goose" -Reset -NewPassword (ConvertTo-SecureString "PASSWORD" -AsPlainText -Force)
Set-ADAccountPassword -Identity "duck" -Reset -NewPassword (ConvertTo-SecureString "PASSWORD" -AsPlainText -Force)
Enable-ADAccount -Identity "goose"
Enable-ADAccount -Identity "duck"
```

---

## Scripts (stored in repo)

| Script | Purpose |
|---|---|
| `Scripts/Windows_Setup.ps1` | Base OS configuration (IP, hostname, firewall, WinRM) |
| `Scripts/AD-Setup.ps1` | AD forest creation and user provisioning |

---

## Related Pages

- [DC2](DC2) — Replica domain controller, replicates from DC1
- [MGMT1](MGMT1) — Management server, domain joined to goose.local
- [FW1](FW1)
