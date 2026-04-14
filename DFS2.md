# DFS02-duck — DFS Replication Target 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | DFS02-duck |
| Role | DFS Replication Target |
| OS | Windows Server 2022 Standard Evaluation |
| OS Version | 10.0.20348 |
| IP Address | 172.16.1.17/24 |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |

---

## Configuration Steps

### SID Fix (Cloned VM)
DFS2 was deployed from a clone and required sysprep to resolve the duplicate SID issue:

```powershell
C:\Windows\System32\Sysprep\sysprep.exe /generalize /reboot /oobe
```

### Static IP (Set After Sysprep)
After sysprep reboot, static IP was configured manually:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress "172.16.1.17" -PrefixLength 24 -DefaultGateway "172.16.1.2"
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "172.16.1.12","172.16.1.13"
```

### Hostname Rename

```powershell
Rename-Computer -NewName "dfs2-duck" -Force -Restart
```

### Domain Join

```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

---

## Notes

- DFS2 acts as the replication target for namespaces hosted on [DFS1](DFS1)
- Sysprep is required any time a Windows Server Core VM is deployed from a clone
- Both DFS1 and DFS2 use identical initial configuration steps; the distinction in role is established through DFS configuration on the domain

---

## Related Pages

- [DFS1](DFS1) — Namespace server, replication source
- [DC1](DC1)
- [DC2](DC2)
