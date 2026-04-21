# RVTM — Duck, Duck, Goose

| # | Requirement                                                                                        | Completion ❌✅| Test | Confirmation |
|---|----------------------------------------------------------------------------------------------------|-----------------|------|-------|
| 1 | Redundant AD using [DC1](DC1)  + [DC2](DC2) — turn off [DC1](DC1) or [DC2](DC2) and still manage AD and login via [WS1](WS1) , [WS2](WS2), [MGMT1](MGMT1) | ✅              | Shut down [DC1](DC1) or [DC2](DC2), log into WS1 with domain account, open ADUC on [MGMT1](MGMT1)  | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-1#test-1--dc1-duck-offline-) [2](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-1#test-2--dc2-duck-offline-) |
| 🦆 |  🦆 🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 🦆🦆   |  🦆 🦆🦆 🦆  |  🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 |  🦆🦆 🦆🦆 |
| 2 | [DHCP1](DHCP1) and [DHCP2](DHCP2)  provide redundant DHCP — turn off [DHCP1](DHCP1) or [DHCP2](DHCP2) and run ipconfig /release and /renew from [WS1](WS1) | ✅   | Shut down [DHCP1](DHCP1) or [DHCP2](DHCP2), run `ipconfig /release` and `/renew` on [WS1](WS1), confirm lease | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-2#test-1--dhcp1-duck-offline-) [2](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-2#test-2--dhcp2-duck-offline-) |
| 3 | [MGMT2](MGMT2) is an Ansible controller that can control the entire domain except workstations and firewall — run interactive commands against all systems | ✅  | On [MGMT2](MGMT2) Run `ansible linux -m ping ; ansible windows -m win_ping`, then Run `{ ansible linux -m shell -a "df -h" ; ansible windows -m win_shell -a "Get-PSDrive C"; } \| less`  against all managed hosts | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-3#test-1--connectivity-check-) [2](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-3#test-2--ad-hoc-disk-space-check-) |
| 🦆 |  🦆 🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 🦆🦆   |  🦆 🦆🦆 🦆  |  🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆🦆 🦆 🦆 🦆 |  🦆🦆 🦆🦆 |
| 4 | Deploy an application not covered in class to Util using an Ansible playbook |  | Run playbook, show application installed and running on Util | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-4) |
| 5 | Join all Windows systems and at least one Linux system to duck.local | ✅| Run `Get-ADComputer -Filter *` on DC1, confirm all systems listed | [1] |
| 6 | Create AD security group linux-admins — members can sudo to root on a Linux system | ✅ | Log in as linux-admins member on Util, run `sudo su -`, confirm root access | [1] |
| 7 | Install Docker and a wiki/application of your choice (not WordPress) |✅ | Show `docker ps` with container running, open app in browser | [1] |
| 8 | GPO — W1 and W2 can remote desktop between one another | ✅ | RDP from W1 to W2 successfully | [1] |
| 9 | GPO — corporate wallpaper applied to W1, W2, and MGMT1 | ✅ | Run `gpupdate /force` on all three, show wallpaper applied | [1] |
| 10 | GPO — move W1 and W2 user profiles and home directories to a DFS share | ✅ | Log into W1 as domain user, confirm profile path and home dir point to DFS | [1] |
| 11 | Use Ansible to install an apt package | ✅ | Run playbook, confirm with `dpkg -l` | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-11#test-1--run-the-playbook-) |
| 12 | Use Ansible to install a yum package | ✅ | Run playbook, confirm with `rpm -q <package>` | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-12#test-1--run-the-playbook-) |
| 13 | Use Ansible to add a new Linux local user (SSH or password) |✅| Run playbook, confirm with `id <username>` | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-13) |
| 14 | Use Ansible to add a new Windows domain user | ✅ | Run playbook, confirm with `Get-ADUser` | [1](https://github.com/Benjamin20771/SYS-265_Final/wiki/Test-14)|
