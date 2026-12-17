# Sophos XG Firewall Labs

## Overview
This folder contains practical Sophos XG Firewall reports covering VLAN configuration, DHCP services, zone management, switch trunking, and inter-VLAN security policies.

## Reports

### 1. Sophos Firewall Practical Lab (LAB4)
**File:** `LAB4.pdf`

Covers:
- Building a 4-node PNETLab topology (Sophos XG, switch, PC1, PC2)
- Accessing the Sophos Web GUI
- Creating VLAN 10 (ACC) and VLAN 20 (HR) on Port1
- Configuring DHCP servers for both VLANs
- Migrating switch ports to 802.1Q trunking with correct access ports
- Verifying clients receive DHCP addresses in the correct VLAN

**Note:** Tasks 5 and 6 (firewall policy and ICMP access) were not completed due to a technical failure in the Sophos VM image (Failsafe mode and Web GUI hanging). The VM image requires re-provisioning by the instructor to complete the policy tasks.

### 2. CCNA and Sophos Firewall Final Exam Report
**File:** `CCNA_Sophos_Final_Exam_Report-Hala.pdf`

Covers:
- Creating VLAN 10 (HR) and VLAN 20 (ACC) on Sophos PortA
- Configuring DHCP services for both VLANs with specified ranges
- Creating dedicated HR and ACC zones
- Assigning VLAN interfaces to their correct zones
- Configuring the core switch and access switch with VLANs and 802.1Q trunking
- Assigning clients and server to the correct VLANs
- Verifying VLAN and trunk configuration

## Tools and Technologies
- Sophos XG Firewall
- PNETLab
- Cisco IOL Layer-2 switch
- Windows clients
- VLANs, DHCP, Zones, 802.1Q Trunking

## Key Learnings
- How to configure VLAN interfaces and DHCP on Sophos XG
- How to create zones and assign interfaces to them
- How to configure 802.1Q trunking between the firewall and switches
- How to verify VLAN membership and trunk status
- The importance of matching switch access ports to the correct VLANs

## Evidence
- `LAB4.pdf`
- `CCNA_Sophos_Final_Exam_Report-Hala.pdf`
