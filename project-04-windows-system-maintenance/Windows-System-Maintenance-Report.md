Project 04 – Windows System Maintenance

1. Project Overview

This project documents basic Windows system administration and maintenance tasks performed on a Windows 11 Pro computer.

Objective: Inspect system information, analyze disk storage, check SSD health, review installed software, and verify Windows Update status.

2. System Information

Component	Result
Operating System	Windows 11 Pro
Version	10.0.26300
OS Build	26300
Manufacturer	HP
Model	HP ProBook 450 G7
Processor	Intel (exact model not recorded)
Installed RAM	8 GB

3. Disk Storage Analysis

Component	Result
Drive	C:
Total Capacity	236 GB
Used Space	149 GB
Free Space	86.7 GB
Free Space Percentage	Approximately 36.7%

Observation: The system has approximately 86.7 GB of available storage space.

4. SSD Health Check

The following PowerShell command was used:

Get-PhysicalDisk

Component	Result
SSD Model	KBG40ZNV256G KIOXIA
Media Type	SSD
Health Status	Healthy
Operational Status	OK
Physical Capacity	Approximately 256 GB

Observation: Windows reports the SSD health status as Healthy and its operational status as OK.

5. Installed Software Inventory

The following applications and components were identified:

* Windows Terminal
* VLC Media Player
* Windows App Runtime
* WinRAR
* WinXVideo AI
* Adobe
* Bonjour
* Windows 11 Installation Assistant
* Internet Download Manager (IDM)
* Microsoft .NET Native Runtime
* Microsoft Edge
* Microsoft OneDrive
* Microsoft Teams
* Microsoft Visual C++ Redistributable
* Microsoft UI XAML
* Outlook
* Microsoft App Installer
* Telegram

6. Windows Update Verification

Result: Windows reported that the system was up to date.

No pending updates were reported during the check.

7. Conclusion

The maintenance assessment confirmed that:

* System information was successfully retrieved.
* Disk storage was inspected.
* The SSD was reported as healthy.
* Installed applications were inventoried.
* Windows Update reported that the system was up to date.

This project demonstrates basic Windows system administration, PowerShell usage, storage inspection, and software inventory skills.

8. Tools Used

* Windows 11 Pro
* PowerShell
* Windows Settings
* Windows Package Manager (winget)
