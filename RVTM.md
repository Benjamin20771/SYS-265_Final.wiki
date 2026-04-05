# RVTM — Duck, Duck, Goose

## Milestone 1

| # | Requirement | Who | Test | Confirmation |
|---|-------------|-----|------|-------|
| 1 | GitHub features set up (Wiki, Issues, Labels, Milestones, Board) |  | Show each feature in the repo |  |
| 2 | Systems can ping each other and reach the internet |  | Ping 8.8.8.8 from DC1 and WS1 | |
| 3 | Domain users created |  | Run `Get-ADUser -Filter *` on DC1 |  |
| 4 | WS1 and WS2 domain joined |  | Run `systeminfo` on both, confirm `duck.local` |  |
| 5 | Redundant AD — one DC can go down and domain still works | | Shut down DC1, log into WS1 with domain account | |

## Milestone 2

| # | Requirement | Who | Test | Video |
|---|-------------|-----|------|-------|
| 6 | Redundant DHCP — one server can go down and clients still get IPs |  | Shut down DHCP1, run `ipconfig /release` and `/renew` on WS1 |  |
| 7 | Ansible (MGMT2) controls all servers except workstations and firewall |  | Run `ansible all -m ping` |  |
| 8 | Util domain joined |  | Run `realm list` on Util, confirm `duck.local` |  |
| 9 | MGMT2 configured as Ansible controller |  | Show inventory file and run an ad-hoc command against all hosts |  |

## Milestone 3

| # | Requirement | Who | Test | Video |
|---|-------------|-----|------|-------|
| 10 | Ansible deploys a new app (not covered in class) to Util | | Run playbook, show app running on Util | |
| 11 | All Windows systems + at least one Linux system joined to domain |  | Run `Get-ADComputer -Filter *` on DC1 |  |
| 12 | `linux-admins` group can sudo to root on a Linux system |  | Log in as linux-admins member, run `sudo su -` |  |
| 13 | Docker running a CMS app (not WordPress) | | Show `docker ps`, open app in browser | |
| 14 | GPO — WS1 and WS2 can RDP to each other |  | RDP from WS1 to WS2 |  |
| 15 | GPO — corporate wallpaper on WS1, WS2, MGMT1 | | Run `gpupdate /force`, show wallpaper on all three | |
| 16 | GPO — user profiles and home dirs redirected to DFS share | | Log into WS1 as domain user, confirm profile path points to DFS |  |
| 17 | Ansible installs an apt package | | Run playbook, confirm with `dpkg -l` | |
| 18 | Ansible installs a yum package |  | Run playbook, confirm with `rpm -q <package>` |  |
| 19 | Ansible adds a Linux local user |  | Run playbook, confirm with `id <username>` |  |
| 20 | Ansible adds a Windows domain user |  | Run playbook, confirm with `Get-ADUser` | |
