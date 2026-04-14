# 🦆🦆🪿 Redundant Active Directory Infrastructure

## Overview
This environment uses two Domain Controllers (DC1-duck and DC2-duck) to provide redundant Active Directory services under the `goose.local` domain. If either DC goes offline, AD authentication and management remains fully functional across all workstations and the management machine.


---

## How Redundancy Works 🦆🦆

- DC1-duck and DC2-duck both host a copy of the AD database and replicate changes to each other
- DNS is configured on both DCs so clients can resolve `goose.local` 🪿 regardless of which DC is online
- W1-duck, W2-duck, and MGMT1-duck are all domain-joined and have both DC IPs listed in their DNS settings

---

## Validation Steps


### [Test 1 — DC1-duck Offline 🦆](https://github.com/user-attachments/assets/b3c35cf7-d89e-4cd8-b6da-9d4fe17a3201)
1. Shut down DC1-duck 🦆
2. Log into W1-duck, W2-duck, and MGMT1-duck with a `goose.local` domain account
3. Verify successful login on all three machines
4. Open **Active Directory Users and Computers** on MGMT1-duck and confirm AD is manageable via DC2-duck 🦆



### [Test 2 — DC2-duck Offline 🦆](https://github.com/user-attachments/assets/e42cb5e5-d039-480d-8f27-d1517b29a17a)
1. Bring DC1-duck back online 🦆, then shut down DC2-duck
2. Repeat the same login and management checks
3. Confirm all three machines authenticate and MGMT1-duck can still manage AD via DC1-duck 🦆

---

## Expected Result 🦆🦆🪿
All `goose.local` domain logins and AD management functions normally with either DC offline, confirming successful redundant AD deployment. 🦆🦆🪿