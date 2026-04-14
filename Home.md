# Duck, Duck, Goose — Enterprise Build Documentation

**SYS-265 Final Project** | Champlain College  
**Team**: Benjamin, Thomas, Jacob  
**Domain**: `goose.local`  
**Network**: `172.16.1.0/24`

---

## About This Wiki

This Wiki serves as the complete technical reference for the Duck, Duck, Goose enterprise build. It is written to be useful both during the project and as a reference going forward. Every system has a dedicated page documenting its build process, configuration files, and verification steps. The RVTM maps every project requirement to a testable procedure and a recorded demonstration.

The documentation evolves with each milestone — pages are considered finalized once the RVTM validation link is populated.

---

## Project Documentation

### Requirements & Testing
- **[RVTM — Requirements Verification Traceability Matrix](RVTM)**  
  All 14 requirements, test procedure, Progression, and link to validation recording.

### Milestone Journals
- [Milestone 1 — Foundation](Milestone-1)
- [Milestone 2 — Services & Automation](Milestone-2)
- Milestone 3 — Final Delivery *(not started)*

---

## System Documentation

### Final Project VMs:

| Page                     | Role                                          | IP             |
|--------------------------|-----------------------------------------------|----------------|
| [FW1](FW1)               | pfSense Firewall / Default Gateway            | 172.16.1.2/24  |
| [DC1](DC1)               | Primary Domain Controller (ADDS + DNS)        | 172.16.1.12/24 |
| [DC2](DC2)               | Redundant Domain Controller (ADDS + DNS)      | 172.16.1.13/24 |
| [MGMT1](MGMT1)           | Management Server (Server 2019 GUI, RSAT)     | 172.16.1.14/24 |
| [DFS1](DFS1)             | DFS Namespace Server (roaming profiles)       | 172.16.1.16/24 |
| [DFS2](DFS2)             | DFS Replication Target                        | 172.16.1.17/24 |
| [WS1](WS1)               | Domain Workstation (Windows 10)               | DHCP           |
| [WS2](WS2)               | Domain Workstation (Windows 10)               | DHCP           |
| [DHCP1](DHCP1)           | Primary DHCP Server (Ubuntu)                  | 172.16.1.10/24 |
| [DHCP2](DHCP2)           | Failover DHCP Server (Ubuntu)                 | 172.16.1.11/24 |
| [MGMT2](MGMT2)           | Ansible Controller (Ubuntu)                   | 172.16.1.20/24 |
| [Docker](Docker)         | Container Host — CMS Application (Ubuntu)     | 172.16.1.5/24  |
| [Util](Util)             | Domain-Joined Utility Server (Ubuntu)         | 172.16.1.15/24 |

---

## System Page Format

Each system page is structured as follows to ensure consistency:

1. **Overview** — OS, IP, hostname, purpose
2. **Build Procedure** — numbered steps, PowerShell/Bash used where possible
3. **Configuration Files** — linked from the repository (`configs/` or `Scripts/`)
4. **Verification** — how to confirm the system is working, linked to RVTM row

---

## Milestone Requirements Summary

The project has 14 testable requirements spanning all three milestones. Here is a high-level view:

**Milestone 1**
- Redundant Active Directory (DC1 + DC2)
- WS1 and WS2 domain joined
- Routing functional

**Milestone 2**
- Redundant DHCP (DHCP1 + DHCP2)
- Ansible controller (MGMT2) managing all servers
- Util domain joined

**Milestone 3**
- Docker with CMS application
- DFS-based roaming profiles via Group Policy
- Group Policy: wallpaper, RDP, profile redirection
- Ansible: apt package, yum package, Linux user, Windows domain user
- `linux-admins` AD group with sudo access on Linux

Full test procedures → **[RVTM](RVTM)**

---

<img width="1070" height="443" alt="DuckDuckGooseProject" src="https://github.com/user-attachments/assets/f0c295e0-304a-4986-a7f5-d5bdf86923cb" />


