# RVTM — Duck, Duck, Goose

## Milestone 1

| # | Requirement | Who | Test | Confirmation |
|---|-------------|-----|------|-------|
| 1 | Redundant AD using DC1 + DC2 — turn off DC1 or DC2 and still manage AD and login via W1, W2, MGMT1 | Jacob | Shut down DC1, log into WS1 with domain account, open ADUC on MGMT1 | [1](https://github.com/user-attachments/assets/f346c90a-dae1-42e9-a205-6a8b61f93632) [2](https://github.com/user-attachments/assets/1da32f2a-84b8-4e1f-a602-ee9743c3244e) |





## Milestone 2

| # | Requirement | Who | Test | Confirmation |
|---|-------------|-----|------|-------|
| 2 | DHCP1 and DHCP2 provide redundant DHCP — turn off DHCP1 or 2 and run ipconfig /release and /renew from W1 | | Shut down DHCP1, run `ipconfig /release` and `/renew` on W1, confirm lease | [link]() |
| 3 | MGMT2 is an Ansible controller that can control the entire domain except workstations and firewall — run interactive commands against all systems | | Run `ansible all -m ping`, then run an ad-hoc command against all managed hosts | [link]() |

## Milestone 3

| # | Requirement | Who | Test | Confirmation|
|---|-------------|-----|------|-------|
| 4 | Deploy an application not covered in class to Util using an Ansible playbook | | Run playbook, show application installed and running on Util | [link]() |
| 5 | Join all Windows systems and at least one Linux system to duck.local | | Run `Get-ADComputer -Filter *` on DC1, confirm all systems listed | [link]() |
| 6 | Create AD security group linux-admins — members can sudo to root on a Linux system | | Log in as linux-admins member on Util, run `sudo su -`, confirm root access | [link]() |
| 7 | Install Docker and a wiki/application of your choice (not WordPress) | | Show `docker ps` with container running, open app in browser | [link]() |
| 8 | GPO — W1 and W2 can remote desktop between one another | | RDP from W1 to W2 successfully | [link]() |
| 9 | GPO — corporate wallpaper applied to W1, W2, and MGMT1 | | Run `gpupdate /force` on all three, show wallpaper applied | [link]() |
| 10 | GPO — move W1 and W2 user profiles and home directories to a DFS share | | Log into W1 as domain user, confirm profile path and home dir point to DFS | [link]() |
| 11 | Use Ansible to install an apt package | | Run playbook, confirm with `dpkg -l` | [link]() |
| 12 | Use Ansible to install a yum package | | Run playbook, confirm with `rpm -q <package>` | [link]() |
| 13 | Use Ansible to add a new Linux local user (SSH or password) | | Run playbook, confirm with `id <username>` | [link]() |
| 14 | Use Ansible to add a new Windows domain user | | Run playbook, confirm with `Get-ADUser` | [link]() |
