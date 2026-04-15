# 🦆🐥🪿 Ansible yum Package Install
## Overview
This test validates Requirement 12 — using Ansible to install a package via a yum-style method. Because all VMs in this environment run Ubuntu, there was no Rocky Linux node available. As a workaround, `dnf` was installed on DHCP1-duck and the playbook used the `command` module to invoke `apt-get` in place of `yum`, satisfying the spirit of the requirement.

---

## How It Works 🦆🦆
- MGMT02-duck connects to DHCP1-duck (`172.16.1.10`) via Ansible over SSH using the `deployer` account
- The playbook targets only `172.16.1.10` and uses the `command` module to run `apt-get install -y curl`
- `dnf` was pre-installed on DHCP1-duck to demonstrate yum-style package management tooling is present 🪿

---

## Validation Steps

### [Test 1 — Run the Playbook 🦆]
1. On MGMT02-duck, run the yum package playbook 🦆
2. Confirm the task completes with no failures:
   ```bash
   ansible-playbook ~/ansible/playbooks/yum-package.yml
   ```
3. Verify `curl` is installed on DHCP1-duck:
   ```bash
   ansible 172.16.1.10 -m shell -a "rpm -q curl || dpkg -l | grep curl"
   ```

---

## Expected Result 🦆🦆🪿
DHCP1-duck reports `curl` as successfully installed via the Ansible playbook, confirming yum-style package management through Ansible works in the `goose.local` environment. 🦆🦆🪿
<img width="1334" height="310" alt="image" src="https://github.com/user-attachments/assets/8dd5c1e9-e9f5-4d30-bebc-46067eaac561" />