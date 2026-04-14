# W01-DUCK — Domain Workstation 1 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | W01-DUCK |
| Role | Domain Workstation |
| OS | Windows 11 Pro |
| OS Version | 10.0.26100 |
| IP Address | DHCP (172.16.1.100–150 pool) |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |

> WS1 used a temporary static IP of `172.16.1.100` during Milestone 1 before DHCP was configured. As of Milestone 2, it receives its address from the DHCP pool.

---

## Configuration Steps

### Initial Setup
1. Ran `Windows_Setup.ps1` from the team GitHub repo
2. Temporary static IP set to `172.16.1.100` (M1); current DHCP lease `172.16.1.103` (M1 only)
3. Renamed hostname to `w1-duck`
4. Pointed DNS to both DCs (`172.16.1.12`, `172.16.1.13`)
5. Enabled Windows Firewall, WinRM, and RDP via setup script

### Domain Join Fix
Domain join failed on first attempt. Root cause was the network profile being set to Public, which blocks domain join operations. Fix:

```powershell
Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private
```

Domain joined manually after fix:

```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

### DHCP Migration (Milestone 2)
After DHCP was operational, WS1 was switched from static IP to DHCP. DHCP lease confirmed from DHCP1:

```powershell
ipconfig /release
ipconfig /renew
ipconfig
```

WS1 received `172.16.1.102` from DHCP1. During DHCP1 failover test, WS1 successfully received `172.16.1.103` from DHCP2, confirming redundancy.

---

## Scripts (stored in repo)

| Script | Purpose |
|---|---|
| `Scripts/Windows_Setup.ps1` | Base OS configuration (hostname, firewall, WinRM) |

---

## Related Pages

- [WS2](WS2)
- [DHCP1](DHCP1)
- [DHCP2](DHCP2)
- [DC1](DC1)
