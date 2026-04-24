# Milestone 3 — GPO, Docker, DFS & Final Documentation

**Team**: Benjamin, Thomas, Jacob
**Domain**: `goose.local`
**Status**: Complete

---

## Overview

Milestone 3 focused on completing the remaining infrastructure requirements for the `goose.local` environment. This included deploying a non-WordPress application to Util via Ansible, installing Docker and deploying BookStack as a containerized wiki, configuring three Group Policy Objects (RDP between workstations, corporate wallpaper, and DFS profile redirection), setting up a redundant DFS namespace with replication between DFS1 and DFS2, and expanding the Ansible inventory to include the DFS servers. Alongside the technical work, the GitHub wiki, RVTM, project board, and network diagram were all updated to reflect the completed state of the project.

---

## Tasks Completed

### 1. Ansible Inventory Update (DFS1 and DFS2)

1. Added DFS1 and DFS2 to the Ansible inventory on MGMT02:
   ```bash
   sudo nano /etc/ansible/hosts
   ```
   Added to the `[windows]` section:
   ```ini
   172.16.1.16
   172.16.1.17
   ```
2. Tested connectivity to confirm both nodes respond:
   ```bash
   ansible windows -m win_ping
   ```

**Verification**: Both DFS nodes responded successfully to `win_ping`.

---

### 2. Deploy Netdata to Util via Ansible (Requirement 4)

1. Created the deployment playbook on MGMT02:
   ```bash
   nano ~/ansible/playbooks/deploy-util-app.yml
   ```
   Content:
   ```yaml
   ---
   - name: Deploy Netdata monitoring to Util
     hosts: 172.16.1.15
     become: yes
     tasks:
       - name: Install required dependencies
         apt:
           name:
             - curl
             - wget
           state: present
           update_cache: no

       - name: Download Netdata install script
         get_url:
           url: https://my-netdata.io/kickstart.sh
           dest: /tmp/netdata-install.sh
           mode: '0755'

       - name: Install Netdata
         command: bash /tmp/netdata-install.sh --non-interactive
         args:
           creates: /usr/sbin/netdata

       - name: Start and enable Netdata service
         service:
           name: netdata
           state: started
           enabled: yes
   ```
2. Ran the playbook:
   ```bash
   ansible-playbook ~/ansible/playbooks/deploy-util-app.yml
   ```
3. Opened the firewall port on Util:
   ```bash
   sudo ufw allow 19999/tcp
   sudo ufw reload
   ```
4. Verified Netdata running:
   ```bash
   sudo systemctl status netdata
   ```
5. Accessed the dashboard from MGMT1 browser:
   ```
   http://172.16.1.15:19999
   ```

**Verification**: Netdata dashboard loaded and displayed live system metrics for Util-duck. ✅

---

### 3. Docker Install and BookStack Deployment (Requirement 7)

1. Installed Docker CE on Docker01-duck:
   ```bash
   sudo apt update
   sudo apt install -y ca-certificates curl gnupg
   sudo install -m 0755 -d /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   sudo chmod a+r /etc/apt/keyrings/docker.gpg
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt update
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   sudo systemctl start docker
   sudo systemctl enable docker
   docker --version
   ```
2. Created the BookStack directory and Docker Compose file:
   ```bash
   mkdir -p ~/bookstack
   cd ~/bookstack
   nano docker-compose.yml
   ```
   Final working `docker-compose.yml`:
   ```yaml
   version: '3'
   services:
     bookstack:
       image: lscr.io/linuxserver/bookstack
       container_name: bookstack
       environment:
         - PUID=1000
         - PGID=1000
         - APP_URL=http://172.16.1.5:6875
         - APP_KEY=<redacted>
         - DB_HOST=bookstack_db
         - DB_PORT=3306
         - DB_USER=bookstack
         - DB_PASS=<redacted>
         - DB_DATABASE=bookstackapp
       volumes:
         - ./bookstack_data:/config
       ports:
         - 6875:80
       restart: unless-stopped
       depends_on:
         - bookstack_db

     bookstack_db:
       image: lscr.io/linuxserver/mariadb
       container_name: bookstack_db
       environment:
         - PUID=1000
         - PGID=1000
         - MYSQL_ROOT_PASSWORD=<redacted>
         - MYSQL_DATABASE=bookstackapp
         - MYSQL_USER=bookstack
         - MYSQL_PASSWORD=<redacted>
       volumes:
         - ./bookstack_db_data:/config
       restart: unless-stopped
   ```
3. Generated `APP_KEY`:
   ```bash
   docker run --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:latest -c "php -r \"echo 'base64:' . base64_encode(random_bytes(32)) . PHP_EOL;\""
   ```
4. Troubleshooting steps taken:
   ```bash
   # Wiped stale config volumes and restarted
   sudo docker compose down
   sudo rm -rf ./bookstack_data
   sudo docker compose up -d

   # Manually edited .env inside container to correct values
   sudo docker exec -it bookstack nano /config/www/.env

   # Wiped DB volume and restarted fresh
   sudo docker compose down
   sudo rm -rf ./bookstack_db_data
   sudo docker compose up -d
   ```
5. Opened the firewall port:
   ```bash
   sudo ufw allow 6875/tcp
   sudo ufw reload
   ```
6. Verified containers running:
   ```bash
   sudo docker compose ps
   ```
7. Accessed BookStack from MGMT1 browser:
   ```
   http://172.16.1.5:6875
   ```

**Verification**: Both containers running; BookStack login page accessible in browser. ✅

---

### 4. GPO — RDP Between W1 and W2 (Requirement 8)

1. Created the `RDP-Workstation` OU and moved workstations into it on MGMT1:
   ```powershell
   Move-ADObject -Identity "CN=W01-DUCK,CN=Computers,DC=goose,DC=local" -TargetPath "OU=RDP-Workstation,DC=goose,DC=local"
   Move-ADObject -Identity "CN=W02-DUCK,CN=Computers,DC=goose,DC=local" -TargetPath "OU=RDP-Workstation,DC=goose,DC=local"
   ```
2. Opened `gpmc.msc` on DC1-duck, created GPO `RDP for Workstations`, and linked it to the `RDP-Workstation` OU.
3. Configured the following settings in the GPO editor:

   **Enable Remote Desktop:**
   > Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections
   > → Allow users to connect remotely using Remote Desktop Services = **Enabled**

   **Set security layer to RDP** (required — SSL mode causes logon failures without a certificate):
   > → Remote Desktop Session Host → Security → Require use of specific security layer = **Enabled → RDP**

   **Disable NLA** (required — Windows 11 enables NLA by default and blocks domain auth):
   > → Require user authentication for remote connections by using NLA = **Disabled**

   **Open firewall for RDP from LAN:**
   > Computer Configuration → Policies → Administrative Templates → Network → Windows Defender Firewall → Domain Profile
   > → Allow inbound Remote Desktop exceptions = **Enabled → 172.16.1.0/24**

   **Configure credential delegation:**
   > Computer Configuration → Policies → Administrative Templates → System → Credentials Delegation
   > → Allow delegating default credentials = **Enabled**
   > Added: `TERMSRV/W01-duck`, `TERMSRV/W02-duck`, `TERMSRV/*.goose.local`
   > → Allow delegating saved credentials with NTLM-only server authentication = **Enabled**
   > Added: `TERMSRV/*.goose.local`

   **Add registry preference to enable RDP:**
   > Computer Configuration → Preferences → Windows Settings → Registry → New Registry Item
   > - Action: Update
   > - Hive: HKEY_LOCAL_MACHINE
   > - Key Path: `SYSTEM\CurrentControlSet\Control\Terminal Server`
   > - Value Name: `fDenyTSConnections`
   > - Type: REG_DWORD
   > - Value: `0`

   **Add Domain Users to Remote Desktop Users via Restricted Groups:**
   > Computer Configuration → Windows Settings → Security Settings → Restricted Groups
   > - Group: Remote Desktop Users
   > - Members: `GOOSE\Domain Users`

4. Applied GPO and verified on both workstations:
   ```powershell
   gpupdate /force
   Restart-Computer -Force
   gpresult /r
   ```
5. Verified the registry key set correctly on W01-duck:
   ```powershell
   Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
   ```
   Returned: `0`
6. Tested RDP from W02-duck to W01-duck:
   ```powershell
   mstsc /v:172.16.1.103
   ```

**Verification**: Successfully logged into W01-duck from W02-duck as `GOOSE\goose`. ✅

---

### 5. GPO — Corporate Wallpaper (Requirement 9)

1. Downloaded wallpaper to the NETLOGON share on DC1-duck:
   ```powershell
   Invoke-WebRequest -Uri "https://www.solidbackgrounds.com/images/1920x1080/1920x1080-dark-gray-solid-color-background.jpg" -OutFile "C:\Windows\SYSVOL\sysvol\goose.local\scripts\wallpaper.jpg"
   ```
2. Verified the file is accessible via the NETLOGON share:
   ```powershell
   Test-Path "\\dc1-duck\netlogon\wallpaper.jpg"
   ```
3. On MGMT1, opened `gpmc.msc` and created GPO `Corporate Wallpaper`, linked to `goose.local`.
4. Navigated to:
   > User Configuration → Policies → Administrative Templates → Desktop → Desktop → Desktop Wallpaper
   - Set to **Enabled**
   - Wallpaper path: `\\dc1-duck\netlogon\wallpaper.jpg`
   - Style: **Fill**
5. Force updated Group Policy on W1, W2, and MGMT1:
   ```powershell
   gpupdate /force
   ```

**Verification**: Corporate wallpaper applied on W01-duck, W02-duck, and MGMT01-duck after GPO update. ✅

---

### 6. DFS Setup and Profile Redirection (Requirement 10)

1. Installed DFS roles on DFS1-duck:
   ```powershell
   Install-WindowsFeature -Name FS-DFS-Namespace, FS-DFS-Replication -IncludeManagementTools
   ```
2. Created the `Profiles` share on DFS1-duck:
   ```powershell
   New-Item -Path "C:\Profiles" -ItemType Directory
   New-SmbShare -Name "Profiles" -Path "C:\Profiles" -FullAccess "goose.local\Domain Admins" -ChangeAccess "goose.local\Domain Users"
   icacls "C:\Profiles" /grant "Domain Users:(OI)(CI)M" /T
   ```
3. Repeated the same steps on DFS2-duck:
   ```powershell
   Install-WindowsFeature -Name FS-DFS-Namespace, FS-DFS-Replication -IncludeManagementTools
   New-Item -Path "C:\Profiles" -ItemType Directory
   New-SmbShare -Name "Profiles" -Path "C:\Profiles" -FullAccess "goose.local\Domain Admins" -ChangeAccess "goose.local\Domain Users"
   icacls "C:\Profiles" /grant "Domain Users:(OI)(CI)M" /T
   ```
4. On MGMT1, installed DFS Management tools and opened `dfsmgmt.msc`:
   ```powershell
   Install-WindowsFeature -Name RSAT-DFS-Mgmt-Con
   dfsmgmt.msc
   ```
5. Created DFS Namespace:
   - Server: `dc1-duck`
   - Namespace name: `Profiles`
   - Type: Domain-based namespace
6. Created DFS Folder `UserProfiles` with two targets:
   - `\\dfs01-duck\Profiles`
   - `\\dfs02-duck\Profiles`
7. Set up replication group between DFS1 and DFS2:
   - Primary member: `dfs01-duck`
   - Topology: Full mesh
   - Default replication schedule
8. Created GPO `DFS Profile Redirection` in `gpmc.msc`, linked to `goose.local`.
9. Navigated to:
   > User Configuration → Policies → Windows Settings → Folder Redirection
   - Configured **Documents** and **Desktop**:
     - Setting: Basic — Redirect everyone's folder to the same location
     - Target: Create a folder for each user under the root path
     - Root Path: `\\goose.local\Profiles\UserProfiles`
10. Force updated Group Policy on W1 and W2:
    ```powershell
    gpupdate /force
    ```
11. Verified redirection on W1:
    ```powershell
    [Environment]::GetFolderPath("MyDocuments")
    ```
    Result: `\\goose.local\Profiles\UserProfiles\goose\Documents`
12. Verified profile folder created on DFS1:
    ```powershell
    Get-ChildItem "C:\Profiles"
    ```

**Verification**: W1 Documents path resolves to the DFS share; user folder created on DFS1. ✅

---

### 7. RVTM Updates (Requirements 4–10)

Updated the RVTM wiki page to mark requirements 4 through 10 as completed, changing their completion status from ❌ to ✅ and adding confirmation screenshot links in the Confirmation column for each requirement.

**Verification**: RVTM reflects all requirements 1–14 with correct completion status and confirmation links.

---

### 8. Project Board Update

Updated the GitHub Project Board to correctly reflect the completed state of Milestone 3. All tasks that were finished were moved to the appropriate done column, ensuring the board accurately represents the current project status rather than showing stale or incorrect state from earlier in the milestone.

**Verification**: Project Board at https://github.com/users/Benjamin20771/projects/3 shows all Milestone 3 tasks as complete.

---

### 9. Network Diagram Update

Updated the network diagram on the wiki to reflect infrastructure changes that occurred during Milestone 3. The updated diagram includes DFS1 and DFS2 as domain-joined Windows Server nodes, Docker01-duck running the BookStack container application, and Util-duck running Netdata — ensuring the diagram accurately represents the full final state of the `goose.local` environment.

**Verification**: Network Diagram wiki page updated and matches the current live environment.

---

## Issues Encountered

| Issue | How It Was Resolved |
| --- | --- |
| BookStack container failed to start due to missing or invalid `APP_KEY` | Generated a valid key using `docker run` with PHP, injected it into the `.env` inside the container |
| Stale `bookstack_data` volume caused container to ignore updated config | Ran `docker compose down`, wiped `./bookstack_data`, and restarted fresh |
| BookStack DB connection errors after config changes | Wiped `./bookstack_db_data` volume and ran `docker compose up -d` to reinitialize the database |
| RDP GPO not applying — NLA was blocking domain authentication | Disabled NLA via GPO: Require user authentication for remote connections = Disabled |
| RDP sessions failing with credential errors | Added credential delegation entries for `TERMSRV/*.goose.local` in the GPO |
| `fDenyTSConnections` not set by GPO alone | Added a Registry Preference item in the GPO to explicitly set the key to `0` |

---

## Milestone 3 Demonstration

**Recording**: Completed ✅



---

*Duck, Duck, Goose — Benjamin, Thomas, Jacob*
