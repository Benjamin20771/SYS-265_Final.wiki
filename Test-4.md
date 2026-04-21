# 🦆🐥🪿 Ansible Application Deployment to Util
## Overview
This test validates Requirement 4 — deploying an application not covered in class to Util-duck using an Ansible playbook. The application chosen was **Netdata**, a real-time system monitoring dashboard. The playbook was run from MGMT02-duck and targeted Util-duck (`172.16.1.15`), installing Netdata and making it accessible in a browser.

---

## How It Works 🦆🦆
- MGMT02-duck connects to Util-duck (`172.16.1.15`) via SSH using the `deployer` account
- The playbook installs dependencies, downloads the Netdata installer script, runs it non-interactively, and enables the service
- Netdata runs on port `19999` and is accessible from any machine on the `172.16.1.0/24` network 🪿
- The firewall on Util-duck was opened for port `19999` to allow browser access

---

## Validation Steps

### [Test 1 — Run the Playbook and Verify Service 🦆](https://github.com/user-attachments/assets/placeholder-4-1)
1. On MGMT02-duck, run the Netdata deployment playbook 🦆
2. Confirm the playbook completes with no failures:
   ```bash
   ansible-playbook ~/ansible/playbooks/deploy-util-app.yml
   ```
3. Verify Netdata is running on Util-duck:
   ```bash
   ansible 172.16.1.15 -m shell -a "sudo systemctl status netdata"
   ```
4. Open a browser on MGMT1-duck and navigate to:
   ```
   http://172.16.1.15:19999
   ```
5. Confirm the Netdata dashboard loads and displays live system metrics for Util-duck

---

## Expected Result 🦆🦆🪿
Netdata is installed and running on Util-duck, the service is enabled on boot, and the monitoring dashboard is accessible from a browser on the `goose.local` network — confirming successful Ansible application deployment to a Linux node. 🦆🦆🪿
