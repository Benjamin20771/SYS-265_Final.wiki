# 🦆🦆🪿 Ansible Control via MGMT2-duck

## Overview
MGMT2-duck serves as the Ansible controller for the `goose.local` domain, capable of running commands and playbooks against all managed systems except workstations and the firewall.

---

## How It Works 🦆🦆

- MGMT2-duck uses Ansible to communicate with all Linux and Windows managed hosts
- Linux hosts are reached via SSH
- Windows hosts are reached via WinRM
- Ad hoc commands can be run interactively against all managed hosts at once

---

## Validation Steps

### [Test 1 — Connectivity Check](https://github.com/user-attachments/assets/57c8513e-8e9a-4abd-91bc-c071a33574c8)🦆
Run a ping against all managed hosts to confirm Ansible can reach them:
```bash
ansible linux -m ping ; ansible windows -m win_ping
```
Verify every host returns `SUCCESS` with `"ping": "pong"`

### [Test 2 — Ad Hoc Disk Space Check](https://github.com/user-attachments/assets/75c87b77-6ff2-4c85-996b-8ba4f5f56dde)🦆
Run an interactive disk space check across all managed hosts and scroll through the output:
```bash
{ ansible linux -m shell -a "df -h" ; ansible windows -m win_shell -a "Get-PSDrive C"; } | less
```
- Linux hosts will return filesystem usage via `df -h`
- Windows hosts will return C drive usage via `Get-PSDrive C`
- Use arrow keys to scroll, `q` to exit

---

## Expected Result 🦆🦆🪿
MGMT2-duck successfully runs interactive ad hoc commands against all managed Linux and Windows hosts in the `goose.local` domain, confirming full Ansible control. 🦆🦆🪿