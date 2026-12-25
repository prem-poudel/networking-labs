# Enterprise Branch Infrastructure Deployment

A small enterprise branch network designed and implemented using Cisco Packet Tracer. The network separates departments using VLANs, uses VLSM for efficient IP address allocation, and connects the branch to two ISP routers for primary and backup connectivity.

![Enterprise Branch Network Topology](./topology.png)

## Project Details

- **Tool:** Cisco Packet Tracer
- **Topics:** VLSM, VLANs, 802.1Q trunking, native VLAN, router-on-a-stick, floating static routes
- **Network:** `172.16.0.0/20`
- **Devices:** Cisco routers, Catalyst 2960 switch, and end devices

## Network Design

The branch network contains two departments and a management network:

| VLAN | Name | Purpose |
|---|---|---|
| 10 | HR | Human Resources |
| 20 | Engineering | Engineering department |
| 99 | Management | Network management |

VLSM is used to allocate IP addresses according to the host requirements of each network.

The branch router connects to two ISP routers:

- **Primary ISP:** Used as the main path for external connectivity.
- **Backup ISP:** Used when the primary path becomes unavailable.

## Implemented Features

- VLSM subnetting using the `172.16.0.0/20` address block.
- VLAN creation and access port assignment.
- 802.1Q trunk configuration between the switch and router.
- Native VLAN changed from VLAN 1 to VLAN 99.
- Inter-VLAN routing using router-on-a-stick.
- Primary static default route.
- Floating static default route with administrative distance 200.
- Connectivity testing and primary-link failure testing.

## Repository Structure

```text
Enterprise-Branch-Infrastructure/
│
├── README.md
├── overview.md
├── address-table.md
│
├── configurations/
│   ├── HQ-ROUTER.txt
│   ├── ISP-ROUTERS.txt 
│   └── BRANCH-SW.txt
│
├── topology.png
│
└── enterprise-branch.pkt
```

## Documentation

| File | Description |
|---|---|
| `overview.md` | Network overview, objectives, devices, and design requirements |
| `address-table.md` | Subnet allocation and device IP addressing |
| `configurations/` | Device configuration commands |
| `screenshots/` | Network topology and verification screenshots |
| `packet-tracer/` | Cisco Packet Tracer project file |

## How to Use

1. Download or clone this repository.
2. Open the `.pkt` file using Cisco Packet Tracer(Version 9.0.1).
3. Review `overview.md` to understand the network design.
4. Refer to `address-table.md` for IP addressing.
5. Check the `configurations/` directory for device configurations.

## Verification

The following tests are used to verify the network:

- Check VLAN membership and trunk status.
- Verify router subinterfaces and inter-VLAN connectivity.
- Verify routing table entries.
- Test connectivity between departments.
- Disconnect the primary ISP link and observe whether the floating static route becomes active.

## Project Status

**In Progress**

Configuration, testing, and documentation are being developed as part of a practical networking lab.