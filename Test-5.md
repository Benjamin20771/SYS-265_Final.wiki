# 🦆🐥🪿 Domain Join — All Windows and Linux Systems
## Overview
This test validates Requirement 5 — joining all Windows systems and at least one Linux system to the `goose.local` domain. All Windows machines (DC1, DC2, MGMT1, DFS1, DFS2, W1, W2) are domain members, and Util-duck (`172.16.1.15`) was joined as the Linux domain member using `realmd` and `sssd`.

---

## How It Works 🦆🦆
- All Windows machines were joined to `goose.local` during initial setup and are listed in Active Directory
- Util-duck was joined to `goose.local` using `realm join` with `realmd` and `sssd` handling authentication
- All joined systems appear under `Get-ADComputer -Filter *` on DC1-duck 🪿

---

## Validation Steps

### [Test 1 — Confirm All Systems in AD 🦆](https://github.com/user-attachments/assets/placeholder-5-1)
1. On DC1-duck, open PowerShell and run:
   ```powershell
   Get-ADComputer -Filter *
   ```
2. Confirm the following machines are listed:
   - `DC1-DUCK`
   - `DC2-DUCK`
   - `MGMT01-DUCK`
   - `DFS01-duck`
   - `DFS02-duck`
   - `W01-DUCK`
   - `W02-DUCK`
   - `UTIL-duck`

### [Test 2 — Verify Linux Domain Join on Util 🦆](https://github.com/user-attachments/assets/placeholder-5-2)
1. On Util-duck, confirm domain membership:
   ```bash
   realm list
   id goose@goose.local
   ```
2. Confirm output shows `goose.local` as the joined domain and the AD user resolves correctly

---

## Expected Result 🦆🦆🪿
All Windows systems and Util-duck appear in Active Directory under `goose.local`, and Util-duck confirms domain membership via `realm list` — proving full domain join coverage across the environment. 🦆🦆🪿
