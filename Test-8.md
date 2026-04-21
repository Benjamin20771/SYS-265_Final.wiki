# 🦆🐥🪿 GPO — Remote Desktop Between W1 and W2
## Overview
This test validates Requirement 8 — configuring a GPO that allows W1-duck and W2-duck to Remote Desktop into each other. The GPO `RDP for Workstations` was created and linked to the `RDP-Workstation` OU, enabling Remote Desktop Services, setting the security layer to RDP, disabling NLA, opening the firewall port, and adding Domain Users to the Remote Desktop Users group.

---

## How It Works 🦆🦆
- W01-DUCK and W02-DUCK were moved into a dedicated `RDP-Workstation` OU in Active Directory
- The GPO enables Remote Desktop, sets the security layer to RDP (to avoid certificate issues), and disables NLA (to allow domain authentication without errors)
- A registry preference sets `fDenyTSConnections = 0` to ensure RDP is enabled at the machine level
- Domain Users are added to the Remote Desktop Users group via Restricted Groups 🪿
- The Windows Firewall is opened for RDP connections from the `172.16.1.0/24` subnet

---

## Validation Steps

### [Test 1 — Apply GPO and Verify Registry 🦆](https://github.com/user-attachments/assets/placeholder-8-1)
1. On W01-DUCK, force a Group Policy update:
   ```powershell
   gpupdate /force
   ```
2. Confirm the GPO applied:
   ```powershell
   gpresult /r
   ```
3. Verify the RDP registry key is set correctly:
   ```powershell
   Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
   ```
   Expected result: `0`

### [Test 2 — RDP from W2 to W1 🦆](https://github.com/user-attachments/assets/placeholder-8-2)
1. On W02-DUCK, open Remote Desktop Connection:
   ```powershell
   mstsc /v:172.16.1.103
   ```
2. Log in as `GOOSE\goose`
3. Confirm successful RDP session to W01-DUCK

---

## Expected Result 🦆🦆🪿
W02-DUCK successfully establishes an RDP session to W01-DUCK using a `goose.local` domain account, confirming the GPO is correctly enabling Remote Desktop across both workstations. 🦆🦆🪿
