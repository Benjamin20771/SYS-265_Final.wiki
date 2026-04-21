# 🦆🐥🪿 GPO — Corporate Wallpaper
## Overview
This test validates Requirement 9 — deploying a corporate wallpaper to W1-duck, W2-duck, and MGMT1-duck via Group Policy. The GPO `Corporate Wallpaper` was created and linked to `goose.local`, pointing all domain machines to a wallpaper image hosted on the DC1-duck NETLOGON share.

---

## How It Works 🦆🦆
- The wallpaper image was downloaded to DC1-duck's NETLOGON share so it is accessible to all domain machines via `\\dc1-duck\netlogon\wallpaper.jpg`
- The GPO uses **User Configuration → Desktop Wallpaper** to set the wallpaper path and style (`Fill`) for all domain users
- The GPO is linked at the `goose.local` domain level so it applies to W1, W2, and MGMT1 🪿
- After `gpupdate /force`, the wallpaper updates on next login or desktop refresh

---

## Validation Steps

### [Test 1 — Apply GPO and Confirm Wallpaper 🦆](https://github.com/user-attachments/assets/placeholder-9-1)
1. On W01-DUCK, W02-DUCK, and MGMT01-DUCK, force a Group Policy update:
   ```powershell
   gpupdate /force
   ```
2. Log out and back in (or refresh the desktop)
3. Confirm the corporate wallpaper is applied on all three machines

### [Test 2 — Verify Wallpaper Path 🦆](https://github.com/user-attachments/assets/placeholder-9-2)
1. Confirm the wallpaper file is accessible from a domain machine:
   ```powershell
   Test-Path "\\dc1-duck\netlogon\wallpaper.jpg"
   ```
   Expected result: `True`

---

## Expected Result 🦆🦆🪿
The corporate wallpaper is displayed on W1-duck, W2-duck, and MGMT1-duck after `gpupdate /force`, and the wallpaper file is confirmed accessible via the NETLOGON share — proving successful GPO-based wallpaper deployment across the `goose.local` domain. 🦆🦆🪿
