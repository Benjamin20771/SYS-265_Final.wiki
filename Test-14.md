# 🦆🐥🪿 Ansible Windows Domain User Creation
## Overview
This test validates Requirement 14 — using Ansible to create a new domain user in Active Directory on DC1-duck. The playbook was run from MGMT02-duck over WinRM and used the `win_domain_user` module to create the user `ansibleuser` directly in AD under the `goose.local` domain.

---

## How It Works 🦆🦆
- MGMT02-duck connects to DC1-duck (`172.16.1.12`) via WinRM using NTLM authentication
- The playbook uses the `win_domain_user` module to create `ansibleuser` in Active Directory and add them to the `Domain Users` group
- A routing conflict on MGMT02-duck (caused by a stray DHCP lease on `ens18`) was resolved before running the playbook 🪿
- User creation is confirmed by running `Get-ADUser ansibleuser` on DC1-duck

---

## Validation Steps

### [Test 1 — Run the Playbook 🦆]
1. On MGMT02-duck, run the Windows domain user playbook 🦆
2. Confirm the task completes with no failures:
   ```bash
   ansible-playbook ~/ansible/playbooks/add-windows-user.yml
   ```
3. Verify `ansibleuser` exists in Active Directory on DC1-duck:
   ```powershell
   Get-ADUser ansibleuser
   ```

---

## Expected Result 🦆🦆🪿
DC1-duck confirms `ansibleuser` exists in Active Directory under `goose.local` with the correct attributes, proving successful Ansible-driven Windows domain user creation from a Linux controller. 🦆🦆🪿
<img width="1658" height="280" alt="image" src="https://github.com/user-attachments/assets/d2c14f82-1c5d-44bf-9c67-5a02ec994f0e" />