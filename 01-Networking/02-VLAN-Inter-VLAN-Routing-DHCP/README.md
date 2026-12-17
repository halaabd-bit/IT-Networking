# VLAN and DHCP (Six-Device Topology)

## Overview
Practical lab on VLAN configuration, traditional inter-VLAN routing, and DHCP server configuration in a six-device PNETLab topology.

## Objectives
- Build a six-device topology (R1, SW1, PC1-PC4)
- Configure VLAN 10 (SALES) and VLAN 20 (IT)
- Assign access ports to the correct VLANs
- Configure traditional inter-VLAN routing on R1
- Configure DHCP pools for both VLANs
- Verify DHCP leases for all four clients

## Tools and Technologies
- PNETLab
- Cisco IOL router and switch images
- VPCS clients
- VLANs, access ports, DHCP

## Lab Environment
- R1 connected to SW1 through two physical links
- SW1 connected to four VPCS clients: PC1 and PC3 in VLAN 10, PC2 and PC4 in VLAN 20
- VLAN 10: `192.168.10.0/24`, gateway `192.168.10.1`
- VLAN 20: `192.168.20.0/24`, gateway `192.168.20.1`
- DHCP excluded range: `.1` to `.10` in both subnets

## Implementation
- Built and labeled the six-device topology
- Configured hostnames, banners, and basic settings on R1 and SW1
- Created VLAN 10 (SALES) and VLAN 20 (IT)
- Assigned access ports: e0/0, e0/2, e1/0 to VLAN 10; e0/1, e0/3, e1/1 to VLAN 20
- Configured R1 interfaces e0/0 and e0/1 with gateway IP addresses
- Configured DHCP excluded addresses and pools SALES and IT
- Enabled DHCP on all four VPCS clients

## Verification and Results
- `show ip route` showed both directly connected networks
- `show ip dhcp binding` showed four valid leases, two per subnet
- Clients received IP addresses from the correct pools

## What I Learned
- How to configure VLANs and access ports on a Layer 2 switch
- How traditional inter-VLAN routing works with two physical router interfaces
- How to configure DHCP pools and exclude reserved addresses
- How to verify VLAN membership, routing, and DHCP leases

## Note
The topology diagram in the report is a proposed design/workbook diagram, and the implementation evidence is provided through the configuration and verification screenshots.

## Evidence
- `PNETLab_Practical_Tasks_6_Devices (1).pdf`
