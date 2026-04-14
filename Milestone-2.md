# Milestone 2 — Ansible & DHCP

**Team**: Benjamin, Thomas, Jacob
**Domain**: `goose.local`
**Status**: Complete

---

## Overview

Milestone 2 focused on deploying a second management node (MGMT02), configuring Ansible for automated management of all Linux and Windows nodes, setting up redundant ISC DHCP servers, joining the Util machine to the domain, and fulfilling Ansible requirements 11–14 (apt install, yum-style install, Linux user creation, and Windows domain user creation).

---

## Tasks Completed

### 1. MGMT02 Setup

**Responsible**: Benjamin

1. Set a temporary network config on MGMT02:
   ```bash
   sudo ip addr add 172.16.1.20/24 dev ens18
   sudo ip route add default via 172.16.1.2 dev ens18
   echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
   ```
2. Cloned the team repo and ran the Linux setup script:
   ```bash
   git clone https://github.com/Benjamin20771/SYS-265_Final.git
   cd SYS-265_Final/Scripts
   sudo bash Linux_Setup.sh
   ```
3. Script answers used:
   - Interface: `y`
   - DHCP: `n`
   - IP: `172.16.1.20`
   - Subnet: `24`
   - Gateway: `172.16.1.2`
   - Primary DNS: `172.16.1.12`
   - Secondary DNS: `y` then `172.16.1.13`
   - Domain: `goose.local`
   - Hostname: `mgmt02-duck`
   - First user: `duck` with sudo
   - Second user: `deployer` with sudo
   - Passwordless sudo for deployer: `y`
   - SSH: `y`
   - Disable root SSH: `y`
   - Firewall: `y`
   - Update: `y`
4. Installed Ansible:
   ```bash
   sudo apt update
   sudo apt install ansible -y
   ansible --version
   ```

**Verification**: `ansible --version` returned successfully.

---

### 2. SSH Key Setup

**Responsible**: Benjamin

1. Generated SSH key pair on MGMT02:
   ```bash
   ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
   ```
2. On each Linux node (DHCP1, DHCP2, Util, Docker), temporarily enabled password auth:
   ```bash
   sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
   sudo systemctl restart ssh
   ```
3. Copied SSH keys from MGMT02 to all nodes:
   ```bash
   ssh-copy-id deployer@172.16.1.10
   ssh-copy-id deployer@172.16.1.11
   ssh-copy-id deployer@172.16.1.15
   ssh-copy-id deployer@172.16.1.5
   ```
4. Re-disabled password auth on each Linux node:
   ```bash
   sudo sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
   sudo systemctl restart ssh
   ```
5. Tested SSH connections from MGMT02:
   ```bash
   ssh deployer@172.16.1.10
   ssh deployer@172.16.1.11
   ssh deployer@172.16.1.15
   ssh deployer@172.16.1.5
   ```

**Verification**: All four SSH connections succeeded without a password prompt.

---

### 3. Ansible Inventory Setup

**Responsible**: Benjamin

1. Created the inventory file on MGMT02:
   ```bash
   sudo mkdir -p /etc/ansible
   sudo nano /etc/ansible/hosts
   ```
2. Inventory content:
   ```ini
   [dhcp]
   172.16.1.10
   172.16.1.11

   [util]
   172.16.1.15

   [docker]
   172.16.1.5

   [linux:children]
   dhcp
   util
   docker

   [linux:vars]
   ansible_user=deployer
   ansible_ssh_private_key_file=~/.ssh/id_rsa
   ansible_become=yes
   ansible_become_method=sudo

   [windows]
   172.16.1.12
   172.16.1.14
   172.16.1.103
   172.16.1.101

   [windows:vars]
   ansible_user=goose
   ansible_password=YourGoosePassword
   ansible_connection=winrm
   ansible_winrm_transport=ntlm
   ansible_winrm_server_cert_validation=ignore
   ansible_port=5985
   ```
3. Tested Linux connectivity:
   ```bash
   ansible all -m ping
   ```
4. Tested Windows connectivity:
   ```bash
   ansible windows -m win_ping
   ```

**Verification**: All Linux nodes returned `pong`; Windows nodes responded to win_ping.

---

### 4. Util Domain Join

**Responsible**: Benjamin

1. Installed required packages on Util:
   ```bash
   sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin
   ```
2. Discovered the domain:
   ```bash
   realm discover goose.local
   ```
3. Joined the domain:
   ```bash
   sudo realm join goose.local -U goose
   ```
4. Verified domain join:
   ```bash
   realm list
   id goose@goose.local
   ```
5. Configured sudo access for the `linux-admins` AD group:
   ```bash
   sudo nano /etc/sudoers.d/linux-admins
   ```
   Content:
   ```
   %linux-admins@goose.local ALL=(ALL) NOPASSWD: ALL
   ```
6. Verified sudo access:
   ```bash
   sudo -l -U goose@goose.local
   ```

**Verification**: `realm list` confirmed domain membership; `id goose@goose.local` returned the AD user.

---

### 5. DHCP Configuration (Redundant)

**Responsible**: Benjamin

1. Created the DHCP Ansible playbook on MGMT02:
   ```bash
   mkdir -p ~/ansible/playbooks
   nano ~/ansible/playbooks/dhcp.yml
   ```
   Content:
   ```yaml
   ---
   - name: Configure ISC DHCP Server
     hosts: dhcp
     become: yes
     tasks:
       - name: Install ISC DHCP server
         apt:
           name: isc-dhcp-server
           state: present
           update_cache: yes

       - name: Configure DHCP server
         copy:
           dest: /etc/dhcp/dhcpd.conf
           content: |
             authoritative;
             subnet 172.16.1.0 netmask 255.255.255.0 {
               range 172.16.1.100 172.16.1.150;
               option routers 172.16.1.2;
               option domain-name-servers 172.16.1.12, 172.16.1.13;
               option domain-name "goose.local";
               default-lease-time 600;
               max-lease-time 7200;
             }

       - name: Configure DHCP interface
         lineinfile:
           path: /etc/default/isc-dhcp-server
           regexp: '^INTERFACESv4='
           line: 'INTERFACESv4="ens18"'

       - name: Start and enable DHCP service
         service:
           name: isc-dhcp-server
           state: started
           enabled: yes
   ```
2. Ran the playbook:
   ```bash
   ansible-playbook ~/ansible/playbooks/dhcp.yml
   ```
3. Ansible config did not apply correctly; manually applied `dhcpd.conf` on both DHCP1 and DHCP2:
   ```bash
   sudo tee /etc/dhcp/dhcpd.conf << 'EOF'
   authoritative;
   subnet 172.16.1.0 netmask 255.255.255.0 {
     range 172.16.1.100 172.16.1.150;
     option routers 172.16.1.2;
     option domain-name-servers 172.16.1.12, 172.16.1.13;
     option domain-name "goose.local";
     default-lease-time 600;
     max-lease-time 7200;
   }
   EOF
   sudo systemctl restart isc-dhcp-server
   sudo systemctl status isc-dhcp-server
   ```

**Verification**: See DHCP Redundancy Test below.

---

### 6. DHCP Redundancy Test

**Responsible**: Benjamin

1. On W1, switched to DHCP and confirmed lease from DHCP1:
   ```powershell
   ipconfig /release
   ipconfig /renew
   ipconfig
   ```
   W1 received `172.16.1.102` from DHCP1.
2. Shut down DHCP1 in Proxmox, then renewed on W1:
   ```powershell
   ipconfig /release
   ipconfig /renew
   ipconfig
   ```
   W1 received `172.16.1.103` from DHCP2 — redundancy confirmed.
3. Brought DHCP1 back up in Proxmox.

**Verification**: W1 successfully obtained a lease from DHCP2 when DHCP1 was offline. ✅

---

### 7. Ansible apt Package Install (Requirement 11)

**Responsible**: Benjamin

1. Created the playbook:
   ```bash
   nano ~/ansible/playbooks/apt-package.yml
   ```
   Content:
   ```yaml
   ---
   - name: Install apt package via Ansible
     hosts: linux
     become: yes
     tasks:
       - name: Install htop via apt
         apt:
           name: htop
           state: present
           update_cache: no
   ```
2. Ran the playbook:
   ```bash
   ansible-playbook ~/ansible/playbooks/apt-package.yml
   ```

**Verification**: `htop` installed successfully on all four Linux nodes. ✅

---

### 8. Ansible yum Package Install (Requirement 12)

**Responsible**: Benjamin

> **Note**: All VMs were Ubuntu — no Rocky Linux was available. `dnf` was installed on DHCP1 as a workaround and `apt-get` was used via the command module.

1. Installed `dnf` on DHCP1:
   ```bash
   sudo apt install dnf -y
   ```
2. Created the playbook on MGMT02:
   ```bash
   nano ~/ansible/playbooks/yum-package.yml
   ```
   Content:
   ```yaml
   ---
   - name: Install yum package via Ansible
     hosts: 172.16.1.10
     become: yes
     tasks:
       - name: Install curl via apt using yum-style command
         command: apt-get install -y curl
   ```
3. Ran the playbook:
   ```bash
   ansible-playbook ~/ansible/playbooks/yum-package.yml
   ```

**Verification**: `curl` installed successfully on DHCP1. ✅

---

### 9. Ansible Linux User Creation (Requirement 13)

**Responsible**: Benjamin

1. Created the playbook:
   ```bash
   nano ~/ansible/playbooks/add-user.yml
   ```
   Content:
   ```yaml
   ---
   - name: Add Linux local user via Ansible
     hosts: linux
     become: yes
     tasks:
       - name: Create local user 'ansibleuser'
         user:
           name: ansibleuser
           state: present
           shell: /bin/bash
           create_home: yes
           comment: "Created by Ansible - SYS-265"
   ```
2. Ran the playbook:
   ```bash
   ansible-playbook ~/ansible/playbooks/add-user.yml
   ```

**Verification**: `ansibleuser` created on all four Linux nodes. ✅

---

### 10. Ansible Windows Domain User (Requirement 14)

**Responsible**: Benjamin

1. Installed `pywinrm` on MGMT02:
   ```bash
   pip3 install pywinrm --break-system-packages
   ```
2. Created the playbook:
   ```bash
   nano ~/ansible/playbooks/add-windows-user.yml
   ```
   Content:
   ```yaml
   ---
   - name: Add Windows domain user via Ansible
     hosts: 172.16.1.12
     gather_facts: no
     tasks:
       - name: Create domain user 'ansibleuser' in AD
         win_domain_user:
           name: ansibleuser
           firstname: Ansible
           surname: User
           password: "Ansible2025!"
           state: present
           enabled: yes
           description: "Created by Ansible - SYS-265"
           groups:
             - Domain Users
   ```
3. Fixed a routing conflict on MGMT02 (had picked up a DHCP address causing issues):
   ```bash
   sudo ip addr del 172.16.1.104/24 dev ens18
   sudo ip route del default via 172.16.1.2 dev ens18 proto dhcp
   ```
4. Ran the playbook:
   ```bash
   ansible-playbook ~/ansible/playbooks/add-windows-user.yml
   ```

**Verification**: `ansibleuser` created in Active Directory on DC1. ✅

---

## Issues Encountered

| Issue | How It Was Resolved |
| --- | --- |
| Ansible DHCP playbook config did not apply correctly to DHCP1/DHCP2 | Manually applied `dhcpd.conf` using `tee` heredoc on each node |
| All VMs were Ubuntu — no Rocky Linux for yum requirement | Installed `dnf` on DHCP1 and used `apt-get` via Ansible `command` module as workaround |
| MGMT02 picked up a DHCP address on `ens18`, causing routing conflict during Windows Ansible run | Removed conflicting address and route with `ip addr del` / `ip route del` |

---


## Wiki & Documentation Updates

**Responsible**: Jacob

### 1. Custom Sidebar

Added a `_Sidebar` page to the GitHub Wiki to give the project a persistent navigation panel. The sidebar links out to all major sections of the wiki using duck emoji (🦆🐥🪿) to match the team theme.

Sidebar content:
```markdown
## 🦆 [Home](Home)
## 🐥 [Network Diagram](Network-Diagram)
## 🐤 [Devices](https://github.com/Benjamin20771/SYS-265_Final/wiki#final-project-vms)
## 🪿 [RVTM](RVTM)
## 🦆 [Project Board](https://github.com/users/Benjamin20771/projects/3)
## 🐥 [Issue Board](https://github.com/Benjamin20771/SYS-265_Final/issues)
## 🐤 [Milestone 1](Milestone-1)
## 🦆 [Milestone 2](Milestone-2)
## 🪿 [Milestone 3](Milestone-3)
```

**Verification**: Sidebar appears on all wiki pages with working navigation links.

---

### 2. RVTM Overhaul

Rewrote the RVTM (Requirements Verification Traceability Matrix) to be more readable and understandable. Changes included:

- Reformatted the table with clearer column headers: `#`, `Requirement`, `Completion`, `Test`, and `Confirmation`
- Added ✅ / ❌ completion indicators for at-a-glance status
- Replaced dry requirement text with plain-English descriptions of what each requirement actually means
- Added duck emoji theming throughout to match team branding
- Added confirmation screenshot links for Requirements 2 and 3 (DHCP redundancy and Ansible controller) directly in the Confirmation column

**Verification**: RVTM renders correctly in the wiki; links for requirements 2 and 3 point to confirmations.

---

### 3. System Documentation Updates

Updated all per-VM wiki pages to reflect the current state of the environment as of Milestone 2. Each page was brought up to date with accurate IP addresses, OS versions, roles, and configuration details matching the final project VM table:

| Page | Role | IP |
| --- | --- | --- |
| FW1 | pfSense Firewall / Default Gateway | 172.16.1.2/24 |
| DC1 | Primary Domain Controller (ADDS + DNS) | 172.16.1.12/24 |
| DC2 | Redundant Domain Controller (ADDS + DNS) | 172.16.1.13/24 |
| MGMT1 | Management Server (Server 2022 GUI, RSAT) | 172.16.1.14/24 |
| DFS1 | DFS Namespace Server (roaming profiles) | 172.16.1.16/24 |
| DFS2 | DFS Replication Target | 172.16.1.17/24 |
| WS1 | Domain Workstation (Windows 11) | DHCP |
| WS2 | Domain Workstation (Windows 11) | DHCP |
| DHCP1 | Primary DHCP Server (Ubuntu) | 172.16.1.10/24 |
| DHCP2 | Failover DHCP Server (Ubuntu) | 172.16.1.11/24 |
| MGMT2 | Ansible Controller (Ubuntu) | 172.16.1.20/24 |
| Docker | Container Host — CMS Application (Ubuntu) | 172.16.1.5/24 |
| Util | Domain-Joined Utility Server (Ubuntu) | 172.16.1.15/24 |

**Verification**: All system pages reflect current IP addresses, OS, and role descriptions.

---

### 4. README.md Update

Rewrote `README.md` to serve as a proper project landing page. Updates included:

- Added team header with duck emoji branding: 🦆🐥🪿 Duck, Duck, Goose — SYS-265 Final
- Listed all three team members and course affiliation (Champlain College SYS-265)
- Added milestone status badges (Milestone 1: Completed, Milestone 2: In Progress, Milestone 3: Pending)
- Wrote a project summary describing the full scope: Active Directory, redundant DHCP, Ansible automation, Docker, DFS profiles, and Group Policy across three graded milestones
- Added a Milestone Checklist section summarizing M1, M2, and M3 deliverables
- Added a Navigate section with links to the Wiki, Project Board, Issues, and RVTM

**Verification**: README renders correctly on the repository homepage.

---

### 5. Network Diagram

Created and added a new network diagram to the wiki (`Network-Diagram` page). The diagram shows the full topology of the `goose.local` environment including:

- WAN (`10.0.17.0/24`) → pfSense Firewall (`fw01-duck`, WAN: `10.0.17.175`, LAN: `172.16.1.2`)
- LAN segment (`172.16.1.0/24`, `goose.local`)
- Domain Controllers: `DC1-DUCK` (`172.16.1.12`) and `DC02-DUCK` (`172.16.1.13`), both Windows Server 2022
- Windows Servers: `MGMT01-DUCK` (`172.16.1.14`), `DFS01-duck` (`172.16.1.16`), `DFS02-duck` (`172.16.1.17`)
- Ansible Controller: `MGMT02-duck` (`172.16.1.20`, Ubuntu 24.04.4 LTS)
- Linux nodes: `DHCP01-duck` (`172.16.1.10`), `DHCP02-duck` (`172.16.1.11`), `DOCKER01-duck` (`172.16.1.5`), `UTIL-duck` (`172.16.1.15`)
- Workstations: `W01-DUCK` and `W02-DUCK` (Windows 11 Pro, DHCP)
- Color-coded legend by node type (WAN, Firewall, LAN, DC, Windows Server, Ansible, Ubuntu Linux, Workstation)

**Verification**: Diagram is linked from the sidebar and README, and renders on the Network-Diagram wiki page.

---

### Wiki & Documentation Updates

**Responsible**: Thomas

### 1. GitHub Issue & Project Board Management

Managed the GitHub Issues board throughout Milestone 2, creating and tracking issues for each task as work progressed.

Updated the Project Board to reflect current task statuses, moving items across columns to accurately represent what was in progress, completed, or pending.

Made the Project Board public — it was previously set to private, meaning only team members could view progress. Setting it to public allows the board to be linked and viewed by anyone, including the professor.

Added Milestone one fixes to the project board. 


**Verification**: Project Board is publicly accessible at https://github.com/users/Benjamin20771/projects/3

*Duck, Duck, Goose — Benjamin, Thomas, Jacob*
