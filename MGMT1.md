# MGMT01-DUCK  — Management Server 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | MGMT01-DUCK |
| Role | Management Server (Server 2019 GUI, RSAT) |
| OS | Windows Server 2022 Standard Evaluation |
| OS Version | 10.0.20348 |
| IP Address | 172.16.1.14/24 |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |

---

## Configuration Steps

### Initial Setup
1. Ran `Windows_Setup.ps1` from the team GitHub repo
2. Set static IP to `172.16.1.14`
3. Renamed hostname to `mgmt01-duck`
4. Pointed DNS to both DCs (`172.16.1.12`, `172.16.1.13`)
5. Enabled Windows Firewall, WinRM, and RDP via setup script
6. RSAT tools installed automatically by `Windows_Setup.ps1`

### Domain Join
Domain join failed on first attempt. Root cause was that the `goose` account had not been enabled yet on DC1. Fix applied on DC1:

```powershell
Enable-ADAccount -Identity "goose"
```

After enabling the account, domain join was completed manually on MGMT1:

```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

### Git Setup
1. Git installed manually via the standalone Windows installer
2. Team GitHub repo cloned to the local filesystem for script access and documentation

---

## Installed Tools

| Tool | Purpose |
|---|---|
| RSAT | Remote Server Administration — manage AD, DNS, DFS from GUI |
| Git | Version control access to the team repo |

---

## Scripts (stored in repo)

| Script | Purpose |
|---|---|
| `Scripts/Windows_Setup.ps1` | Base OS configuration (IP, hostname, firewall, WinRM, RSAT) |

---

## Related Pages

- [DC1](DC1)
- [DC2](DC2)
- [MGMT2](MGMT2)
