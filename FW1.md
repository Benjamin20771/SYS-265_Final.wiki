# fw01-duck — pfSense Firewall / Default Gateway

## Overview

| Field | Value |
|---|---|
| Hostname | fw01-duck |
| Role | pfSense Firewall / Default Gateway |
| OS | pfSense CE |
| Version | 2.7.2-RELEASE (FreeBSD 14.0-CURRENT amd64) |
| WAN IP | 10.0.17.175 |
| LAN IP | 172.16.1.2/24 |
| Domain | goose.local |

---

## Network Interfaces

| Interface | IP Address | Notes |
|---|---|---|
| WAN (em0) | 10.0.17.175 | Upstream network 10.0.17.0/24, gateway 10.0.17.2 |
| LAN (em1) | 172.16.1.2/24 | Default gateway for all LAN hosts |

---

## Configuration Steps

### WAN Interface
- Assigned WAN to the 10.0.17.0/24 upstream network
- Fixed gateway set to `10.0.17.2`
- Disabled "Block bogon networks"
- Disabled "Block private networks" (required for lab routing)

### LAN Interface
- Assigned static IP `172.16.1.2/24`
- Serves as the default gateway for all machines on the `goose.local` LAN

### NAT & Firewall Rules
- NAT configured for LAN-to-WAN outbound traffic
- LAN allow rule verified to permit traffic from `172.16.1.0/24` to any destination
- Routing confirmed working between LAN and WAN segments

---

## Verification

- Confirmed LAN hosts can reach WAN via `ping` through the firewall
- Confirmed routing between 172.16.1.0/24 and 10.0.17.0/24 is functional

---

## Related Pages

- [DC1](DC1)
- [DC2](DC2)
- [DHCP1](DHCP1)
- [DHCP2](DHCP2)
