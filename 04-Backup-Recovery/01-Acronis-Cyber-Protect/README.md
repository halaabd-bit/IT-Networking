# Acronis Cyber Protect Labs

## Overview
This folder contains practical reports on deploying and managing Acronis Cyber Protect Cloud on a Windows client, covering endpoint protection, URL filtering, application control, backup, and recovery.

## Reports

### 1. Acronis Cyber Protect Lab Report
**File:** `Acronis_Lab_Report_Hala.pdf`

Covers:
- Deploying the Acronis Cyber Protect agent on a Windows machine
- Using the Cyber Protect Console for endpoint protection
- Antimalware, URL filtering, and device control
- Scheduled scans and self-protection
- Backup and recovery
- Alert monitoring
- Remote Monitoring and Management (RMM): inventory, remote access, patch management, software deployment, and vulnerability assessment

### 2. Acronis Cyber Protect Final Practical Exam
**File:** `Acronis_Final_Practical_Exam_Hala_Abdullah.pdf`

Covers:
- Installing and registering the Acronis agent on the C1 device
- Creating and assigning a Protection Plan
- Enabling Endpoint Detection and Response (EDR)
- Creating a URL Filtering rule to block `portal.domotz.com`
- Enabling Application Control to block Microsoft Edge (`msedge.exe`)
- Verifying that the website and Edge are blocked
- Creating a Files/Folders backup plan with Cloud storage as destination
- Backing up the `hala-backup` folder
- Deleting the original folder and recovering it from a recovery point
- Verifying that the recovered folder and files are available

## Tools and Technologies
- Acronis Cyber Protect Cloud
- Windows 11 client (C1)
- Acronis Cyber Protect Agent
- Protection Plans
- EDR, URL Filtering, Application Control
- Files/Folders Backup and Recovery

## Lab Environment
- Windows 11 client device (C1) in the lab environment
- Acronis Cloud console at `https://eu2-cloud.acronis.com/`
- PNETLab topology with the client connected to the network

## Verification and Results
- Agent installed and device registered in the Acronis Console
- Protection Plan created and applied without errors
- EDR enabled
- `portal.domotz.com/login` blocked (connection reset)
- Microsoft Edge blocked from running (access error)
- Backup job completed successfully
- Original folder deleted, then recovered from a recovery point
- Recovered folder and both test files verified on the Desktop

## What I Learned
- How to deploy the Acronis agent and register a device
- How to create and apply Protection Plans
- How to configure URL Filtering and Application Control
- How backup plans and recovery points work in Acronis Cyber Protect
- How to restore deleted files from a cloud backup

## Evidence
- `Acronis_Lab_Report_Hala.pdf`
- `Acronis_Final_Practical_Exam_Hala_Abdullah.pdf`
