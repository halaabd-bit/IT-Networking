# Windows Server Hands-On Final Exam

## Overview
Practical final exam for the MCSA course covering Active Directory Domain Services, file sharing, NTFS permissions, and Group Policy (AppLocker).

## Objectives
- Install and configure AD DS on Windows Server
- Create an IT OU and a student user
- Join a Windows client to the domain
- Create security groups and manage membership
- Create and share an IT folder with share permissions
- Configure advanced NTFS permissions on a subfolder
- Disable permission inheritance on a subfolder

## Tools and Technologies
- Windows Server (Domain Controller, DNS, File Server)
- Windows Client
- Active Directory Users and Computers
- NTFS and Share Permissions
- Group Policy (AppLocker)

## Lab Environment
The server (domain controller, DNS and file server) is in VLAN 20 at `192.168.20.2`. The Windows client is in VLAN 10. The domain name is `company.local`.

## Implementation

### Task 1: Create the IT OU and Student User
- Created the user `halaabd` inside the IT OU.
- Set a complex password with "User must change password at next logon".
- The client could not resolve `company.local` because it was using automatic DNS. Fixed by setting the Preferred DNS server manually to `192.168.20.2`.
- Joined the client to `company.local` and moved the CLIENT computer into the IT OU.
- Signed in with the student account and changed the password at first logon.

### Task 2: Create the IT Security Groups
- Created two Global Security groups in the IT OU: `IT-Students` and `Manger`.
- Created three test users: `TestOne`, `TestTwo`, `TestThree`.
- Added the three test users to `IT-Students`.
- Added `IT-Students` as a member of `Manger`.

### Task 3: Create and Share the IT Folder
- Created `C:\IT-Share` with three subfolders: `Assignments`, `Firestone`, `Resources`.
- Shared the folder and set share permissions:
  - `IT-Students`: Change and Read
  - `Administrators`: Full Control
- Opened `\\192.168.20.2\IT-Share` from the client and confirmed all three folders are visible.

### Task 4: Protect the Firestone Folder
- Added `TestOne` to the security list of the `Firestone` folder.
- Allowed: open, read, create files and folders, write attributes.
- Left unticked: Delete, Change permissions, Take ownership.
- Signed in as `TestOne` on the client.
- Confirmed `TestOne` can create `TESTONE.txt` and the `TEST` subfolder.
- Confirmed `TestOne` cannot delete the `Firestone` folder ("Folder Access Denied").

### Task 5: Disable Permission Inheritance
- Created the `Subfirestone` subfolder inside `Firestone`.
- Disabled permission inheritance on `Subfirestone` from its parent folder.

## Verification and Results
- Domain join succeeded after fixing DNS on the client.
- `nslookup company.local` returned an answer from `192.168.20.2`.
- Group membership was verified in Active Directory Users and Computers.
- Share access was verified from the client using `\\192.168.20.2\IT-Share`.
- NTFS permissions were verified by signing in as `TestOne` and testing create/delete actions.

## What I Learned
- A domain client must use the domain controller as its DNS server to resolve the domain name.
- Share permissions and NTFS permissions work together; the most restrictive permission applies.
- Advanced NTFS permissions allow fine-grained control over what a user can and cannot do.
- Disabling inheritance lets a subfolder have its own independent permission set.

## Evidence
- `Windows_Server_Exam_Report.pdf` contains the full report with screenshots.
