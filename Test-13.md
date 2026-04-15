# 🦆🐥🪿 Ansible Linux Local User Creation
## Overview
This test validates Requirement 13 — using Ansible to create a new local user on all Linux nodes in the `goose.local` environment. The playbook was run from MGMT02-duck and targeted all four Linux nodes: DHCP1, DHCP2, Util, and Docker. The new user `ansibleuser` was created with a home directory and bash shell.

---

## How It Works 🦆🦆
- MGMT02-duck connects to all Linux nodes via SSH using the `deployer` account
- The playbook uses the `user` module to create a local account named `ansibleuser` on every host in the `[linux]` inventory group
- User creation is confirmed by running `id ansibleuser` on each node 🪿

---

## Validation Steps

### [Test 1 — Run the Playbook 🦆]()
1. On MGMT02-duck, run the user creation playbook 🦆
2. Confirm all four nodes return `ok` or `changed` — no failures:
   ```bash
   ansible-playbook ~/ansible/playbooks/add-user.yml
   ```
3. Verify `ansibleuser` exists on all Linux nodes:
   ```bash
   ansible linux -m shell -a "id ansibleuser"
   ```

---

## Expected Result 🦆🦆🪿
All four Linux nodes (`DHCP1`, `DHCP2`, `Util`, `Docker`) confirm `ansibleuser` exists with a valid UID, home directory, and bash shell, proving successful Ansible-driven user creation across the `goose.local` Linux infrastructure. 🦆🦆🪿
<img width="1344" height="510" alt="image" src="https://github.com/user-attachments/assets/0e6c5c2c-b6bf-48be-8fd1-6cf78177d02a" />
