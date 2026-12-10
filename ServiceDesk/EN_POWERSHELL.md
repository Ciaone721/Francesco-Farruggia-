# PowerShell & CMD Troubleshooting Toolkit          [![<- Back](https://img.shields.io/badge/Back-555555?style=forthebadge&logo=github&logoColor=white)](../EN.md)

[![Italiano](https://img.shields.io/badge/Italiano-008C45?style=for-the-badge)](IT_POWERSHELL.md)
[![English](https://img.shields.io/badge/English-0078D4?style=for-the-badge)](EN_POWERSHELL.md)

## Overview

Welcome to my **PowerShell & CMD Troubleshooting Toolkit**!

This project is a collection of Windows troubleshooting scripts developed during my experience as a **Service Desk Modern Workplace Specialist @ WeAreProject**.

The main objective of this project is to simplify common troubleshooting procedures, automate repetitive diagnostic tasks, and improve efficiency when investigating Windows-related issues.

Several scripts were developed following real-world Service Desk cases, including system crashes, Blue Screens of Death (BSOD), Windows component corruption, and software troubleshooting.

The toolkit includes both **PowerShell and Windows Batch scripts**, designed to be executed through Command Prompt (CMD).

Each tool includes technical documentation explaining its functionality, commands, parameters, and practical use cases.

## Project Objectives

The main objectives of this project are:

- Automate repetitive Service Desk troubleshooting operations.
- Simplify Windows system diagnostics.
- Reduce the time required to investigate common Windows issues.
- Provide accessible command-line troubleshooting tools.
- Document practical solutions developed from real-world support scenarios.
- Improve technical knowledge of Windows administration, PowerShell, and CMD.

## Available Tools

### 1. Windows System Repair - DISM & SFC

**Category:** Windows System Repair

This script automates the execution of two built-in Windows repair utilities: Deployment Image Servicing and Management (DISM) and System File Checker (SFC).

It can help investigate Windows component corruption and damaged system files.

**Main Features:**

- Repairs corruption in the Windows component store.
- Scans protected Windows system files.
- Attempts to restore damaged system files.
- Supports troubleshooting of Windows instability.

**Documentation:**

[![View Documentation](https://img.shields.io/badge/View_Documentation-0078D4?style=for-the-badge&logo=github&logoColor=white)](../Scripts/EN_DISM.md)

---

### 2. BSOD Log Analysis

**Category:** Windows Event Log Analysis

This script retrieves Windows System events associated with Blue Screens of Death, unexpected shutdowns, and system crashes.

It uses PowerShell through CMD to identify relevant events.

**Main Features:**

- Searches Event IDs 41, 1001, and 6008.
- Retrieves the latest 20 matching events.
- Displays event timestamps, providers, and descriptions.
- Supports initial BSOD troubleshooting.

**Documentation:**

[![View Documentation](https://img.shields.io/badge/View_Documentation-0078D4?style=for-the-badge&logo=github&logoColor=white)](../Scripts/EN_BSOD.md)

---

### 3. Windows Event Viewer Analysis

**Category:** Windows Event Log Analysis

This script retrieves the latest 50 events from the Windows System Event Log using the built-in Windows Event Utility (`wevtutil`).

Unlike the BSOD analysis script, it does not filter specific Event IDs.

**Main Features:**

- Retrieves the latest 50 Windows System events.
- Displays events from newest to oldest.
- Uses CMD without requiring PowerShell.
- Supports troubleshooting of drivers, services, and system errors.

**Documentation:**

[![View Documentation](https://img.shields.io/badge/View_Documentation-0078D4?style=for-the-badge&logo=github&logoColor=white)](../Scripts/EN_EVENTVIEWER.md)

---

### 4. Program & File Search

**Category:** File System Troubleshooting

This script performs a recursive search for files, programs, and directories within a selected Windows drive.

It uses PowerShell through CMD and allows the technician to specify both the drive and the search term.

**Main Features:**

- Allows selection of the target drive.
- Performs recursive file system searches.
- Supports partial filename matching.
- Displays complete paths of matching results.
- Helps locate application files and installation directories.

**Documentation:**

[![View Documentation](https://img.shields.io/badge/View_Documentation-0078D4?style=for-the-badge&logo=github&logoColor=white)](../Scripts/EN_FILE.md)

---

### 5. Hypervisor BSOD Troubleshooting

**Category:** Windows Hypervisor & BSOD Analysis

These scripts were developed following real-world Service Desk cases involving BSOD errors potentially associated with the Windows Hypervisor.

They allow technicians to enable or disable Hypervisor startup through Windows Boot Configuration Data Editor (`bcdedit`).

**Main Features:**

- Enables Windows Hypervisor startup.
- Disables Windows Hypervisor startup.
- Modifies boot configuration through BCDEdit.
- Supports diagnostic testing of virtualization-related instability.
- Allows restoration of the original Hypervisor startup configuration.

**Documentation:**

[![View Documentation](https://img.shields.io/badge/View_Documentation-0078D4?style=for-the-badge&logo=github&logoColor=white)](../Scripts/EN_HYPERVISOR.md)

---

## Technologies Used

### Scripting Languages & Tools

![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

![CMD](https://img.shields.io/badge/-CMD-000000?style=for-the-badge&logo=windowsterminal&logoColor=white)

![Windows](https://img.shields.io/badge/-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)

### Windows Utilities

- DISM (Deployment Image Servicing and Management)
- SFC (System File Checker)
- Windows Event Viewer
- WEVTUTIL (Windows Event Utility)
- BCDEdit (Boot Configuration Data Editor)
- PowerShell Get-WinEvent
- PowerShell Get-ChildItem

## How to Use

1. Select one of the available troubleshooting tools.
2. Open its technical documentation using the **View Documentation** button.
3. Review the script description and  Important Notes

- Some scripts require administrator privileges.
- Certain scripts modify Windows system or boot configurations.
- Scripts should only be executed on authorized systems.
- Always review the documentation before executing a script.
- Diagnostic results should be verified before applying corrective actions.
- Hypervisor configuration changes may affect virtualization and security features.
- These scripts are intended to assist troubleshooting, not replace complete root-cause analysis.

## Author

**Francesco Farruggia**

Service Desk Modern Workplace Specialist @ WeAreProject

Interested in Cybersecurity, Windows troubleshooting, system administration, and IT infrastructure.
---
