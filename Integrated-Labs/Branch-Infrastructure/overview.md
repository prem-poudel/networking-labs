## Overview

A small branch office network with two departments (Human Resources and Engineering) and a management VLAN. One router connects the branch to two ISPs. The primary ISP carries all traffic, and a floating static route takes over through the backup ISP if the primary link fails.

## Objectives

- Divide 172.16.0.0/20 into subnets using VLSM
- Create VLANs 10, 20 and 99 and configure access ports and a trunk
- Change the trunk native VLAN from 1 to 99
- Route between VLANs using sub-interfaces
- Configure a primary default route and a floating backup route (AD 200)
- Test connectivity and failover

## Devices

| Label | Model |
|---|---|
| [HQ-ROUTER] | [Cisco 2911] |
| ISP-PRIMARY | [ISR 4331] |
| ISP-BACKUP | [ISR 4331] |
| BRANCH-SW | Catalyst 2960 |
| PC-HR-01, PC-HR-02 | Generic PC |
| PC-ENG-01, PC-ENG-02 | Generic PC |

## Topology

![Topology](screenshots/topology.png)

## IP Design
| Segment | Requirement |
|---|---|
| Engineering (VLAN 20) | Up to 450 concurrent devices |
| Human Resources (VLAN 10) | Up to 100 concurrent devices |
| Management / Native (VLAN 99) | 14 administrative hosts |
| WAN link 1 | Point-to-point, HQ-ROUTER to ISP-PRIMARY |
| WAN link 2 | Point-to-point, HQ-ROUTER to ISP-BACKUP |