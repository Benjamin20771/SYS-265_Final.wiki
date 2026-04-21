# 🦆🐥🪿 Docker Install and BookStack Deployment
## Overview
This test validates Requirement 7 — installing Docker on the Docker VM and deploying a wiki/application of the team's choice (not WordPress). The application chosen was **BookStack**, an open-source wiki and documentation platform. It was deployed using Docker Compose on Docker01-duck (`172.16.1.5`) and is accessible from a browser on the `goose.local` network.

---

## How It Works 🦆🦆
- Docker CE was installed on Docker01-duck using the official Docker apt repository
- BookStack and its MariaDB database were deployed as containers using Docker Compose
- BookStack runs on port `6875` and connects internally to the `bookstack_db` container
- The firewall on Docker01-duck was opened for port `6875` to allow browser access from the LAN 🪿

---

## Validation Steps

### [Test 1 — Confirm Containers Running 🦆](https://github.com/user-attachments/assets/placeholder-7-1)
1. On Docker01-duck, confirm both containers are up:
   ```bash
   sudo docker compose ps
   ```
2. Verify both `bookstack` and `bookstack_db` show as `running`

### [Test 2 — Access BookStack in Browser 🦆](https://github.com/user-attachments/assets/placeholder-7-2)
1. From MGMT1-duck, open a browser and navigate to:
   ```
   http://172.16.1.5:6875
   ```
2. Confirm the BookStack login page loads
3. Log in with the default credentials:
   - **Email**: `admin@admin.com`
   - **Password**: `password`
4. Confirm the BookStack dashboard is accessible and functional

---

## Expected Result 🦆🦆🪿
Both Docker containers are running on Docker01-duck, and the BookStack wiki is accessible from a browser on the `goose.local` network — confirming successful Docker installation and application deployment. 🦆🦆🪿
