# Milestone 2 — Automation & Expansion

**Team**: Benjamin, Thomas, Jacob
**Domain**: `goose.local`
**Status**: In Progress

---

## Overview

Brief description of what was accomplished this milestone.

---

## GitHub Features

### Wiki

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Issues

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Labels

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Milestones

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Boards

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

## Tasks Completed

### Redundant Linux DHCP

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Ansible Controller and Nodes

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Util Domain Join

**Responsible**: Benjamin

1. Set temporary network config manually before running script:
```bash
sudo ip addr add 172.16.1.15/24 dev ens18
sudo ip route add default via 172.16.1.2
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```
2. Cloned the GitHub repo and ran `Linux_Setup.sh` — configured static IP (`172.16.1.15/24`, gateway `172.16.1.2`), set hostname to `util-duck`, created `duck` user with sudo, created `deployer` user with passwordless sudo, disabled root SSH login, configured UFW firewall, and updated all system packages

**Verification**: System is reachable at `172.16.1.15`, SSH access confirmed, and `duck`/`deployer` accounts are functional.

---

### MGMT02 Configuration

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

### Documentation Updated

**Responsible**: ???

1. Step one
2. Step two
3. Step three

**Verification**: How you confirmed it worked.

---

## Issues Encountered

| Issue | How It Was Resolved |
| --- | --- |
| Describe problem | Describe fix |

---

## Milestone 2 Demonstration

**Recording**: ???

---

*Duck, Duck, Goose — Benjamin, Thomas, Jacob*