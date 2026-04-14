# DFS01-duck — DFS Namespace Server 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | DFS01-duck |
| Role | DFS Namespace Server (roaming profiles) |
| OS | Windows Server 2022 Standard Evaluation |
| OS Version | 10.0.20348 |
| IP Address | 172.16.1.16/24 |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |

---

## Configuration Steps

### SID Fix (Cloned VM)
DFS1 was deployed from a clone and required sysprep to resolve the duplicate SID issue:

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /reboot /oobe
```

### Static IP (Set After Sysprep)
After sysprep reboot, static IP was configured manually since the setup script had not yet run:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "172.16.1.16" -PrefixLength 24 -DefaultGateway "172.16.1.2"
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "172.16.1.12","172.16.1.13"
```

### Hostname Rename

```powershell
Rename-Computer -NewName "dfs1-duck" -Force -Restart
```

### Domain Join

```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

---

## Notes

- DFS1 serves as the primary DFS Namespace server for roaming profiles in `goose.local`
- Sysprep is required any time a Windows Server Core VM is deployed from a clone
- DFS replication target is [DFS2](DFS2) at `172.16.1.17`

---

## Related Pages

- [DFS2](DFS2) — Replication target
- [DC1](DC1)
- [DC2](DC2)
