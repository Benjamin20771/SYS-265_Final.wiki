# MGMT02-duck — Ansible Controller 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | MGMT02-duck |
| Role | Ansible Controller |
| OS | Ubuntu 24.04.4 LTS |
| Kernel | 6.8.0-107-generic |
| IP Address | 172.16.1.20/24 |
| Gateway | 172.16.1.2 |
| DNS Primary | 172.16.1.12 |
| DNS Secondary | 172.16.1.13 |
| Domain | goose.local |
| Users | duck (sudo), deployer (passwordless sudo) |

---

## Configuration Steps

### Temporary Network (Pre-Script)
Before running the setup script, network was configured manually so the machine could reach the repo:

```bash
sudo ip addr add 172.16.1.20/24 dev ens18
sudo ip route add default via 172.16.1.2 dev ens18
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

### Linux Setup Script
```bash
git clone https://github.com/Benjamin20771/SYS-265_Final.git
cd SYS-265_Final/Scripts
sudo ./Linux_Setup.sh
```

Script answers used:

| Prompt | Answer |
|---|---|
| Configure interface? | y |
| Use DHCP? | n |
| IP Address | 172.16.1.20 |
| Subnet prefix | 24 |
| Gateway | 172.16.1.2 |
| Primary DNS | 172.16.1.12 |
| Secondary DNS | y, then 172.16.1.13 |
| Domain | goose.local |
| Hostname | MGMT02-duck |
| First user | duck (sudo) |
| Second user | deployer (sudo) |
| Passwordless sudo for deployer | y |
| Configure SSH | y |
| Disable root SSH login | y |
| Configure UFW firewall | y |
| Run system update | y |

### Ansible Installation
```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

### SSH Key Distribution
Generate SSH key pair on MGMT2:
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
```

Temporarily enable password auth on each Linux target node (DHCP1, DHCP2, Util, Docker):
```bash
sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

Copy keys to all Linux nodes:
```bash
ssh-copy-id deployer@172.16.1.10
ssh-copy-id deployer@172.16.1.11
ssh-copy-id deployer@172.16.1.15
ssh-copy-id deployer@172.16.1.5
```

Re-disable password auth on each target after key copy:
```bash
sudo sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

Test SSH connections:
```bash
ssh deployer@172.16.1.10
ssh deployer@172.16.1.11
ssh deployer@172.16.1.15
ssh deployer@172.16.1.5
```

### Routing Fix
MGMT2 picked up a DHCP address after DHCP was activated, causing a routing conflict. Removed the conflicting address:

```bash
sudo ip addr del 172.16.1.104/24 dev ens18
sudo ip route del default via 172.16.1.2 dev ens18 proto dhcp
```

---

## Ansible Inventory

File location: `/etc/ansible/hosts`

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

Connectivity tests:
```bash
ansible all -m ping        # Linux nodes
ansible windows -m win_ping  # Windows nodes
```

---

## Ansible Playbooks

All playbooks are stored in `~/ansible/playbooks/` and committed to the team repo.

### dhcp.yml — Deploy ISC DHCP Server
```bash
ansible-playbook ~/ansible/playbooks/dhcp.yml
```

### apt-package.yml — Install htop on all Linux nodes
```bash
ansible-playbook ~/ansible/playbooks/apt-package.yml
```

### yum-package.yml — Install curl on DHCP1 (workaround)
> Note: All VMs in this environment run Ubuntu. dnf was installed on DHCP1 as a workaround for the yum requirement, and curl was installed via the `command` module using `apt-get`.

```bash
ansible-playbook ~/ansible/playbooks/yum-package.yml
```

### add-user.yml — Create ansibleuser on all Linux nodes
```bash
ansible-playbook ~/ansible/playbooks/add-user.yml
```

### add-windows-user.yml — Create ansibleuser in Active Directory
```bash
ansible-playbook ~/ansible/playbooks/add-windows-user.yml
```

---

## Installed Packages

| Package | Purpose |
|---|---|
| ansible | Automation controller |
| pywinrm | Python WinRM library for Ansible Windows modules |

pywinrm install command:
```bash
pip3 install pywinrm --break-system-packages
```

---

## Scripts (stored in repo)

| File | Purpose |
|---|---|
| `Scripts/Linux_Setup.sh` | Base Ubuntu configuration |
| `ansible/playbooks/dhcp.yml` | ISC DHCP deployment |
| `ansible/playbooks/apt-package.yml` | Install htop on Linux nodes |
| `ansible/playbooks/yum-package.yml` | Install curl on DHCP1 |
| `ansible/playbooks/add-user.yml` | Create ansibleuser on Linux nodes |
| `ansible/playbooks/add-windows-user.yml` | Create ansibleuser in AD |
| `ansible/inventory/hosts` | Ansible inventory |

---

## Related Pages

- [DHCP1](DHCP1)
- [DHCP2](DHCP2)
- [Util](Util)
- [Docker](Docker)
- [MGMT1](MGMT1)
