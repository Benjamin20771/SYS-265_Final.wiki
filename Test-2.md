# 🦆🦆🪿 Redundant DHCP Infrastructure

## Overview
This environment uses two DHCP servers (DHCP1-duck and DHCP2-duck) to provide redundant DHCP services to the `goose.local` LAN. If either DHCP server goes offline, IP address assignment remains fully functional for all workstations.


---

## How Redundancy Works 🦆🦆

- DHCP1-duck and DHCP2-duck are configured in DHCP failover mode, sharing the same scope
- Both servers can issue leases to clients on the LAN independently
- If one server goes offline, the other continues to assign and renew IP addresses without interruption

---

## Validation Steps

### [Test 1 — DHCP1-duck Offline](https://github.com/user-attachments/assets/55188cb4-50e6-4018-821f-f456ee2263bf) 🦆



1. Shut down DHCP1-duck 🦆
2. On W1-duck, open Command Prompt and run:
```cmd
ipconfig /release
ipconfig /renew
```
3. Verify W1-duck receives a valid IP address from DHCP2-duck 🦆
4. Run `ipconfig /all` and confirm the DHCP server listed is DHCP2-duck

### [Test 2 — DHCP2-duck Offline](https://github.com/user-attachments/assets/eef94656-fcc2-4296-b9a1-62f140f1fb42) 🦆



1. Bring DHCP1-duck back online 🦆, then shut down DHCP2-duck
2. On W1-duck, open Command Prompt and run:
```cmd
ipconfig /release
ipconfig /renew
```
3. Verify W1-duck receives a valid IP address from DHCP1-duck 🦆
4. Run `ipconfig /all` and confirm the DHCP server listed is DHCP1-duck

---

## Expected Result 🦆🦆🪿
W1-duck successfully obtains an IP address via DHCP with either server offline, confirming successful redundant DHCP deployment. 🦆🦆🪿