DHCP02-duck — Failover DHCP Server 🦆🦆🪿

# Overview

# | Field | Value |
# |---|---|
# | Hostname | DHCP02-duck |
# | Role | Failover DHCP Server |
# | OS | Ubuntu 24.04.4 LTS |
# | Kernel | 6.8.0-107-generic |
# | IP Address | 172.16.1.11/24 |
# | Gateway | 172.16.1.2 |
# | DNS | 172.16.1.12, 172.16.1.13 |
# | Domain | goose.local |
# | Users | duck (sudo), deployer (passwordless sudo) |

# ---

# Configuration Steps

## Temporary Network (Pre-Script)

# ```bash
# sudo ip addr add 172.16.1.11/24 dev ens18
# sudo ip route add default via 172.16.1.2
# echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
# ```

## Linux Setup Script
# ```bash
# git clone https://github.com/Benjamin20771/SYS-265_Final.git
# cd SYS-265_Final/Scripts
# sudo ./Linux_Setup.sh
# ```

# Configured: static IP `172.16.1.11`, hostname `dhcp2-duck`, users `duck` and `deployer`, SSH hardening, UFW firewall, system update.

## SSH Key (from MGMT2)
# The `deployer` user's SSH public key was distributed from MGMT2 during Ansible setup. See [MGMT2](MGMT2) for the key distribution procedure.

# ---

# DHCP Configuration

# DHCP config was applied manually (same as DHCP1 — Ansible config did not apply correctly on first run).

## /etc/dhcp/dhcpd.conf

# ```conf
# authoritative;

# subnet 172.16.1.0 netmask 255.255.255.0 {
    # range 172.16.1.100 172.16.1.150;
    # option routers 172.16.1.2;
    # option domain-name-servers 172.16.1.12, 172.16.1.13;
    # option domain-name "goose.local";
    # default-lease-time 600;
    # max-lease-time 7200;
# }
# ```

# Applied manually:
# ```bash
# sudo tee /etc/dhcp/dhcpd.conf << 'EOF'
# authoritative;

# subnet 172.16.1.0 netmask 255.255.255.0 {
    # range 172.16.1.100 172.16.1.150;
    # option routers 172.16.1.2;
    # option domain-name-servers 172.16.1.12, 172.16.1.13;
    # option domain-name "goose.local";
    # default-lease-time 600;
    # max-lease-time 7200;
# }
# EOF
# sudo systemctl restart isc-dhcp-server
# sudo systemctl status isc-dhcp-server
# ```

# ---

# Failover Verification

# DHCP2 served as the failover during the Milestone 2 redundancy test. When DHCP1 was shut down in Proxmox, WS1 successfully received `172.16.1.103` from DHCP2, confirming failover is operational.

# ---

# Ansible Packages Installed

# | Package | Playbook | Result |
# |---|---|---|
# | htop | apt-package.yml | Installed successfully |
# | ansibleuser | add-user.yml | Local user created |

# ---

# Scripts (stored in repo)

# | File | Purpose |
# |---|---|
# | `Scripts/Linux_Setup.sh` | Base Ubuntu configuration |
# | `ansible/playbooks/dhcp.yml` | ISC DHCP deployment (Ansible) |
# | `configs/dhcpd.conf` | DHCP server configuration file |

# ---

# Related Pages

# - [DHCP1](DHCP1)
# - [MGMT2](MGMT2)
# - [WS1](WS1)
