# DOCKER01-duck — Container Host (CMS Application) 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | DOCKER01-duck |
| Role | Container Host — CMS Application |
| OS | Ubuntu 24.04.4 LTS |
| Kernel | 6.8.0-107-generic |
| IP Address | 172.16.1.5/24 |
| Gateway | 172.16.1.2 |
| Domain | goose.local |
| Users | duck (sudo), deployer (passwordless sudo) |

---

## Configuration Steps

### Temporary Network (Pre-Script)

```bash
sudo ip addr add 172.16.1.5/24 dev ens18
sudo ip route add default via 172.16.1.2
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

### Linux Setup Script
```bash
git clone https://github.com/Benjamin20771/SYS-265_Final.git
cd SYS-265_Final/Scripts
sudo ./Linux_Setup.sh
```

Configured: static IP `172.16.1.5`, hostname `docker-duck`, users `duck` and `deployer`, SSH hardening, UFW firewall, system update.

### SSH Key (from MGMT2)
The `deployer` user's SSH public key was distributed from MGMT2. See [MGMT2](MGMT2) for the key distribution procedure.

---

## Ansible Packages Installed

| Package | Playbook | Result |
|---|---|---|
| htop | apt-package.yml | Installed successfully |
| ansibleuser | add-user.yml | Local user created |

---

## Notes

- Docker (the container runtime) and CMS application deployment are planned for a future milestone
- This host is managed by Ansible from [MGMT2](MGMT2) and is included in the `[docker]` inventory group

---

## Scripts (stored in repo)

| File | Purpose |
|---|---|
| `Scripts/Linux_Setup.sh` | Base Ubuntu configuration |

---

## Related Pages

- [MGMT2](MGMT2)
- [FW1](FW1)
