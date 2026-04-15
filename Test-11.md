# 🦆🐥🪿 Ansible apt Package Install
## Overview
This test validates Requirement 11 — using Ansible to install an apt package across all Linux nodes in the `goose.local` environment. The playbook was run from MGMT02-duck and targeted all four Linux nodes: DHCP1, DHCP2, Util, and Docker.

---

## How It Works 🦆🦆
- MGMT02-duck acts as the Ansible controller and connects to all Linux nodes via SSH using the `deployer` account
- The playbook uses the `apt` module to install `htop` on all hosts in the `[linux]` inventory group
- Successful installation is confirmed on each node using `dpkg -l | grep htop` 🪿

---

## Validation Steps

### [Test 1 — Run the Playbook 🦆](<img width="1336" height="510" alt="image" src="https://github.com/user-attachments/assets/123badf9-6a1c-4b2b-bb0f-397c10f3a034" />)

1. On MGMT02-duck, run the apt package playbook 🦆
2. Confirm all four nodes return `ok` or `changed` — no failures
   ```bash
   ansible-playbook ~/ansible/playbooks/apt-package.yml
   ```
3. Verify `htop` is installed on each node:
   ```bash
   ansible linux -m shell -a "dpkg -l | grep htop"
   ```

---

## Expected Result 🦆🦆🪿
All four Linux nodes (`DHCP1`, `DHCP2`, `Util`, `Docker`) report `htop` as installed, confirming successful Ansible apt package deployment across the `goose.local` Linux infrastructure. 🦆🦆🪿
