# W02-DUCK — Domain Workstation 2 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | W02-DUCK |
| Role | Domain Workstation |
| OS | Windows 11 Pro |
| OS Version | 10.0.26100 |
| IP Address | DHCP (172.16.1.100–150 pool) |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |

> WS2 used a temporary static IP of `172.16.1.101` during Milestone 1 before DHCP was configured. As of Milestone 2, it receives its address from the DHCP pool.

---

## Configuration Steps

### Initial Setup
1. Ran `Windows_Setup.ps1` from the team GitHub repo
2. Temporary static IP set to `172.16.1.101` (M1); current DHCP lease confirmed (M1 only)
3. Renamed hostname to `w2-duck`
4. Pointed DNS to both DCs (`172.16.1.12`, `172.16.1.13`)
5. Enabled Windows Firewall, WinRM, and RDP via setup script

### Domain Join
WS2 domain join completed successfully without the network profile fix that was required on WS1:

```powershell
Add-Computer -DomainName "goose.local" -Credential (Get-Credential) -Restart -Force
```

### DHCP Migration (Milestone 2)
After DHCP was operational, WS2 was switched from static IP to DHCP. It is also a target in the Ansible Windows inventory (`172.16.1.101` entry in `/etc/ansible/hosts` on MGMT2).

---

## Scripts (stored in repo)

| Script | Purpose |
|---|---|
| `Scripts/Windows_Setup.ps1` | Base OS configuration (hostname, firewall, WinRM) |

---

## Related Pages

- [WS1](WS1)
- [DHCP1](DHCP1)
- [DHCP2](DHCP2)
- [DC1](DC1)
- [MGMT2](MGMT2)
