# DC02-DUCK — Redundant Domain Controller 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | DC02-DUCK |
| Role | Redundant Domain Controller (ADDS + DNS) |
| OS | Windows Server 2022 Standard Evaluation |
| OS Version | 10.0.20348 |
| IP Address | 172.16.1.13/24 |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12 (DC1) |
| Domain | goose.local |

---

## Configuration Steps

### SID Fix (Cloned VM)
DC2 was deployed from a clone and required sysprep to resolve the duplicate SID issue before any other configuration:

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /reboot /oobe
```

### Initial Setup
1. Ran `Windows_Setup.ps1` from the team GitHub repo after sysprep completed
2. Set static IP to `172.16.1.13`
3. Renamed hostname to `dc2-duck`
4. Pointed DNS to DC1 (`172.16.1.12`)
5. Enabled Windows Firewall, WinRM, and RDP via setup script

### Active Directory Promotion
1. Ran `AD-Setup.ps1` to promote dc2-duck as a replica domain controller
2. Script auto-detected DC1 and replicated the `goose.local` forest
3. AD replication from DC1 confirmed successful

---

## Scripts (stored in repo)

| Script | Purpose |
|---|---|
| `Scripts/Windows_Setup.ps1` | Base OS configuration (IP, hostname, firewall, WinRM) |
| `Scripts/AD-Setup.ps1` | Replica DC promotion, joins existing goose.local domain |

---

## Notes

- DC2 provides redundant DNS and ADDS for `goose.local`
- All domain-joined machines should point to both `172.16.1.12` and `172.16.1.13` for DNS
- Sysprep is required any time a Windows Server Core VM is deployed from a clone

---

## Related Pages

- [DC1](DC1) — Primary DC, source of replication
- [FW1](FW1)
