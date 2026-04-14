# DHCP01-duck — Primary DHCP Server 🦆🦆🪿

## Overview

| Field | Value |
|---|---|
| Hostname | DHCP01-duck |
| Role | Primary DHCP Server |
| OS | Ubuntu 24.04.4 LTS |
| Kernel | 6.8.0-107-generic |
| IP Address | 172.16.1.10/24 |
| Gateway | 172.16.1.2 |
| DNS | 172.16.1.12, 172.16.1.13 |
| Domain | goose.local |
| Users | duck (sudo), deployer (passwordless sudo) |

---

## Configuration Steps

### Temporary Network (Pre-Script)

```bash
sudo ip addr add 172.16.1.10/24 dev ens18
sudo ip route add default via 172.16.1.2
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

### Linux Setup Script
```bash
git clone https://github.com/Benjamin20771/SYS-265_Final.git
cd SYS-265_Final/Scripts
sudo ./Linux_Setup.sh
```

Configured: static IP `172.16.1.10`, hostname `dhcp1-duck`, users `duck` and `deployer`, SSH hardening, UFW firewall, system update.

### SSH Key (from MGMT2)
The `deployer` user's SSH public key was distributed from MGMT2 during Ansible setup. See [MGMT2](MGMT2) for the key distribution procedure.

After key copy, password authentication was re-disabled:

```bash
sudo sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

---

## DHCP Configuration

DHCP was deployed via Ansible playbook from MGMT2. The Ansible-generated config did not apply correctly on first run, so the config was applied manually.

### ISC DHCP Server Install
```bash
sudo apt install isc-dhcp-server -y
```

### /etc/dhcp/dhcpd.conf

```conf
authoritative;

subnet 172.16.1.0 netmask 255.255.255.0 {
    range 172.16.1.100 172.16.1.150;
    option routers 172.16.1.2;
    option domain-name-servers 172.16.1.12, 172.16.1.13;
    option domain-name "goose.local";
    default-lease-time 600;
    max-lease-time 7200;
}
```

Applied manually:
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

### /etc/default/isc-dhcp-server
Interface binding set via Ansible:
```
INTERFACESv4="ens18"
```

---

## Failover / Redundancy

DHCP1 is the primary server. [DHCP2](DHCP2) at `172.16.1.11` serves as the failover. Redundancy was verified during Milestone 2:

1. WS1 released and renewed its lease — received `172.16.1.102` from DHCP1
2. DHCP1 was shut down in Proxmox
3. WS1 released and renewed — received `172.16.1.103` from DHCP2
4. DHCP1 brought back online

---

## Ansible Packages Installed

| Package | Playbook | Result |
|---|---|---|
| htop | apt-package.yml | Installed successfully |
| dnf | manual | Installed as yum workaround |
| curl | yum-package.yml | Installed via apt-get command module |
| ansibleuser | add-user.yml | Local user created |

---

## Scripts (stored in repo)

| File | Purpose |
|---|---|
| `Scripts/Linux_Setup.sh` | Base Ubuntu configuration |
| `ansible/playbooks/dhcp.yml` | ISC DHCP deployment (Ansible) |
| `configs/dhcpd.conf` | DHCP server configuration file |

---

## Related Pages

- [DHCP2](DHCP2)
- [MGMT2](MGMT2)
- [WS1](WS1)
- [WS2](WS2)
