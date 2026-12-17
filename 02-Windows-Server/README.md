# Windows Server Labs (MCSA)

## Overview
This folder contains practical Windows Server reports covering Active Directory Domain Services, FSMO roles, high availability, file sharing, NTFS permissions, and Group Policy.

## Reports

### 1. Windows Server Hands-On Final Exam Report
**File:** `Windows_Server_Exam_Report.pdf`

Covers:
- Installing and configuring AD DS
- Creating the IT OU and student user
- Joining a Windows client to the domain
- Creating security groups and managing membership
- Creating and sharing the IT folder with share permissions
- Configuring advanced NTFS permissions on the Firestone folder
- Disabling permission inheritance on Subfirestone

**Environment:** Server in VLAN 20 (`192.168.20.2`), client in VLAN 10, domain `company.local`.

### 2. Lab 5: FSMO Roles and High Availability
**File:** `Lab5_Report.pdf`

Covers:
- Understanding the five FSMO roles in Active Directory
- Transferring and seizing FSMO roles
- Configuring a secondary domain controller as a backup
- Ensuring continuity of service if the primary domain controller fails
- Verifying role ownership after failover

## Tools and Technologies
- Windows Server (Domain Controller, DNS, File Server)
- Windows Client
- Active Directory Users and Computers
- Active Directory Sites and Services
- NTFS and Share Permissions
- Group Policy

## Key Learnings
- A domain client must use the domain controller as its DNS server to resolve the domain name.
- Share permissions and NTFS permissions work together; the most restrictive permission applies.
- Advanced NTFS permissions allow fine-grained control over user actions.
- Disabling inheritance lets a subfolder have its own independent permission set.
- FSMO roles must be managed carefully, and a secondary domain controller provides redundancy if the primary fails.
- Understanding role transfer vs. role seizure is essential for disaster recovery in Active Directory.

## Evidence
- `Windows_Server_Exam_Report.pdf`
- `Lab5_Report.pdf`
