# VLAN and Trunking Labs

**Environment:** Cisco Packet Tracer  
**Topics:** VLAN configuration, access ports, trunk ports, inter-switch communication and connectivity troubleshooting.

## Lab 1: VLAN Basics

**Network:** 192.168.10.0/24
![VLAN Basics Topology](./vlan-basics.topology.png)

### What I Practised
- Created VLANs and assigned switch ports to specific VLANs.
- Moved devices between VLANs and observed connectivity changes.
- Tested how incorrect VLAN assignment affects communication.
- Shut down switch interfaces and restored them using `no shutdown`.
- Configured and tested host IP addressing.
- Observed ARP resolution and ICMP echo requests/replies.

### Verification Commands
- `show vlan brief`
- `show interfaces status`
- `show mac address-table dynamic`
- `ping`

### Key Learning
Understood how VLAN membership separates Layer 2 broadcast domains and how incorrect port assignments or interface states can cause connectivity issues.

---

## Lab 2: VLAN Trunking
**Network:** 192.168.1.0/24
![VLAN Trunking Topology](./vlan-trunk.topology.png)

### What I Practised
- Configured access ports for end devices.
- Configured trunk links between network devices.
- Used 802.1Q encapsulation for VLAN traffic across trunk links.
- Configured native VLAN on trunk interfaces.
- Controlled VLANs allowed across trunk links.
- Observed native VLAN mismatch warnings using CDP.
- Verified VLAN and trunk configurations.

### Verification Commands
- `show interfaces trunk`
- `show interfaces status`
- `show vlan brief`
- `show running-config`
- `show cdp neighbors`

### Key Learning
Understood how trunk links carry traffic for multiple VLANs between network devices using VLAN tags, and how native VLAN mismatches can cause configuration inconsistencies.

---

**Tools:** Cisco Packet Tracer, Cisco IOS CLI