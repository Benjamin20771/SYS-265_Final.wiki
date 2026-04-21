# 🦆🐥🪿 AD Security Group — linux-admins Sudo Access
## Overview
This test validates Requirement 6 — creating an Active Directory security group called `linux-admins` whose members can `sudo` to root on a Linux system. The group was created in AD and Util-duck was configured via `/etc/sudoers.d/linux-admins` to grant passwordless sudo to all members of that group.

---

## How It Works 🦆🦆
- The `linux-admins` group exists in Active Directory under `goose.local`
- Util-duck is domain-joined and running `sssd`, allowing it to resolve AD group membership
- A sudoers rule grants `%linux-admins@goose.local ALL=(ALL) NOPASSWD: ALL`, giving any group member full root access via sudo
- Members of `linux-admins` can log into Util-duck with their domain credentials and immediately run `sudo su -` 🪿

---

## Validation Steps

### [Test 1 — Log In and Confirm Sudo Access 🦆](https://github.com/user-attachments/assets/placeholder-6-1)
1. Log into Util-duck as a member of the `linux-admins` AD group (e.g. `goose@goose.local`)
2. Run:
   ```bash
   sudo su -
   ```
3. Confirm root shell is granted without a password prompt
4. Optionally verify the sudoers rule is in place:
   ```bash
   sudo -l -U goose@goose.local
   ```

---

## Expected Result 🦆🦆🪿
A domain user who is a member of the `linux-admins` AD group can log into Util-duck and escalate to root via `sudo su -` without being prompted for a password, confirming the AD security group integration with Linux sudo. 🦆🦆🪿
