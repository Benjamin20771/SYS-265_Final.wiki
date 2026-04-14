# UTIL-duck — Domain-Joined Utility Server 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | UTIL-duck |
| Role | Domain-Joined Utility Server |
| OS | Ubuntu 24.04.4 LTS |
| Kernel | 6.8.0-107-generic |
| IP Address | 172.16.1.15/24 |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |
| Users | duck (sudo), deployer (passwordless sudo) |

---

## Configuration Steps

### Temporary Network (Pre-Script)

```bash
sudo ip addr add 172.16.1.15/24 dev ens18
sudo ip route add default via 172.16.1.2
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

### Linux Setup Script
```bash
git clone https://github.com/Benjamin20771/SYS-265_Final.git
cd SYS-265_Final/Scripts
sudo ./Linux_Setup.sh
```

Configured: static IP `172.16.1.15`, hostname `util-duck`, users `duck` and `deployer`, SSH hardening, UFW firewall, system update.

### SSH Key (from MGMT2)
The `deployer` user's SSH public key was distributed from MGMT2. See [MGMT2](MGMT2) for the key distribution procedure.

---

## Active Directory Domain Join

Util is the only Ubuntu host joined to the `goose.local` domain.

### Required Packages
```bash
sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin
```

### Domain Discovery
```bash
realm discover goose.local
```

### Domain Join
```bash
sudo realm join goose.local -U goose
```

### Verification
```bash
realm list
id goose@goose.local
```

### Sudo Access for linux-admins Group
Created sudoers rule so members of the `linux-admins` AD group get passwordless sudo:

```bash
sudo nano /etc/sudoers.d/linux-admins
```

Content of `/etc/sudoers.d/linux-admins`:
```
%linux-admins@goose.local ALL=(ALL) NOPASSWD: ALL
```

Verification:
```bash
sudo -l -U goose@goose.local
```

---

## Ansible Packages Installed

| Package | Playbook | Result |
|---|---|---|
| htop | apt-package.yml | Installed successfully |
| ansibleuser | add-user.yml | Local user created |

---

## Scripts (stored in repo)

| File | Purpose |
|---|---|
| `Scripts/Linux_Setup.sh` | Base Ubuntu configuration |
| `configs/sudoers.d/linux-admins` | Sudoers file for linux-admins AD group |

---

## Related Pages

- [MGMT2](MGMT2)
- [DC1](DC1)
- [DC2](DC2)
