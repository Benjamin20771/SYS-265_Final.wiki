# 🦆🐥🪿 GPO — DFS User Profiles and Home Directories
## Overview
This test validates Requirement 10 — using a GPO to redirect W1 and W2 user profiles and home directories to a DFS share. The GPO `DFS Profile Redirection` was created and linked to `goose.local`, redirecting the Documents and Desktop folders for all domain users to `\\goose.local\Profiles\UserProfiles`. DFS replication between DFS1-duck and DFS2-duck ensures the share is redundant.

---

## How It Works 🦆🦆
- DFS1-duck (`172.16.1.16`) and DFS2-duck (`172.16.1.17`) both have a `Profiles` share at `C:\Profiles`
- A DFS Namespace (`\\goose.local\Profiles`) was created on DC1-duck with a `UserProfiles` folder that targets both DFS1 and DFS2
- A replication group between DFS1 and DFS2 keeps both shares in sync using a full mesh topology
- The GPO redirects each user's Documents and Desktop to `\\goose.local\Profiles\UserProfiles` with a per-user subfolder created automatically 🪿
- When a domain user logs into W1 or W2, their profile folders are transparently stored on the DFS share

---

## Validation Steps

### [Test 1 — Verify Folder Redirection on W1 🦆](https://github.com/user-attachments/assets/placeholder-10-1)
1. On W01-DUCK, force a Group Policy update and log back in as a domain user:
   ```powershell
   gpupdate /force
   ```
2. Check the Documents folder path:
   ```powershell
   [Environment]::GetFolderPath("MyDocuments")
   ```
   Expected result:
   ```
   \\goose.local\Profiles\UserProfiles\goose\Documents
   ```

### [Test 2 — Confirm Profile Folder Created on DFS1 🦆](https://github.com/user-attachments/assets/placeholder-10-2)
1. On DFS1-duck, confirm the user profile folder was created automatically:
   ```powershell
   Get-ChildItem "C:\Profiles"
   ```
2. Confirm the `goose` user folder is present

---

## Expected Result 🦆🦆🪿
W1-duck's Documents folder resolves to the DFS share path, and the corresponding user folder appears on DFS1-duck — confirming successful GPO-driven profile and home directory redirection to the `goose.local` DFS infrastructure. 🦆🦆🪿
