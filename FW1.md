# [Firewall]

| | |
|---|---|
| **Hostname** | fw01-duck |
| **OS** | pfSense 2.7.2|
| **IP Addresses** | WAN 10.0.17.175/24 UG 10.0.17.2 LAN 172.16.1.2/24 | 
| **Role** | Firewall |
| **Responsible** | Being a Gateway |

---

## Build Steps

1. Step one

Configured WAN interface on 10.0.17.175 network with a Upstream Gateway of 10.0.17.2

2. Step two

Configured LAN interface at 172.16.1.2

3. Step three

Disable block bogon networks and block private networks

4. Step four

NAT and LAN allow rules verified

5. Step Five

Verify that routing is working between LAN and WAN by pinging 8.8.8.8


---

## Configuration Files

N/A

---

## Verification


<img width="1426" height="569" alt="image" src="https://github.com/user-attachments/assets/d21a30c1-c22d-4b0c-b9e2-c57b9995d6f8" />

Ping from FW01-duck to 8.8.8.8

---

*Last updated: Milestone 1*
