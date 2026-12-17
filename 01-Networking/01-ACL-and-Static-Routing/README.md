# ACL and Static Routing

## Overview
Practical lab on Access Control Lists (ACLs) and Static Routing, covering traffic filtering and manual route configuration in a two-router topology.

## Objectives
- Compare Standard and Extended ACLs
- Configure static routes between network segments
- Apply an Extended ACL to filter traffic
- Verify connectivity before and after ACL configuration

## Tools and Technologies
- Cisco Packet Tracer / PNETLab
- Routers R1 and R2
- IPv4 addressing
- Access Control Lists (ACLs)
- Static Routing

## Lab Environment
- PC-A in `192.168.10.0/24` connected to R1
- PC-B in `192.168.20.0/24` connected to R2
- R1 and R2 connected through `10.10.10.0/30`
- Standard and Extended ACL concepts researched and applied

## Implementation
- Configured interfaces and IP addresses on R1 and R2
- Configured static routes on both routers
- Verified routing tables
- Tested connectivity with ping before ACL
- Configured Extended ACL 100 on R2 to deny traffic from `192.168.10.10` to `192.168.20.10`
- Applied ACL 100 inbound on R2 Ethernet0/0
- Tested connectivity again after ACL

## Verification and Results
- Routing tables showed directly connected and static routes
- Ping from PC-A to PC-B succeeded before ACL
- Ping from PC-B to PC-A succeeded before ACL
- After ACL, ping from PC-A to PC-B failed ("Destination net unreachable")
- Ping from PC-B to PC-A still succeeded
- `show access-lists` showed matches on the deny and permit entries

## What I Learned
- Standard ACL filters only by source IP; Extended ACL filters by source, destination, protocol and port
- Standard ACL should be placed closest to the destination; Extended ACL closest to the source
- Static routes provide manual path control between networks
- ACL direction and interface placement are critical for correct filtering

## Evidence
- `ACL LAB2.pdf`
