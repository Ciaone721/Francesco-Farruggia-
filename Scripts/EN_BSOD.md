# BSOD Log Analysis - Windows Event Viewer  [![<- Back](https://img.shields.io/badge/Back-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/EN_POWERSHELL.md)

## Description

This script allows technicians to identify and analyze Windows system events associated with Blue Screens of Death (BSOD), system crashes, and unexpected restarts.

It uses PowerShell through Command Prompt (CMD) to query Windows Event Logs and retrieve information useful for troubleshooting.

The script searches for the latest 20 events matching the following Event IDs:

- **41 - Kernel-Power**
- **1001 - BugCheck / Windows Error Reporting**
- **6008 - EventLog**

These events can provide valuable information when investigating operating system instability and unexpected shutdowns.

## Script

```bat
@echo off

title Controllo BSOD Log

echo [1/1] Ricerca eventi 41, 1001 e 6008...

echo.

powershell -NoProfile -Command "Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,1001,6008} -MaxEvents 20 | Select-Object TimeCreated, Id, ProviderName, Message | Format-List"

pause
```

## Command Explanation

### 1. Running PowerShell through CMD

```cmd
powershell -NoProfile -Command
```

This command allows PowerShell instructions to be executed directly from Windows Command Prompt.

**Parameters:**

- `powershell`: launches Windows PowerShell.
- `-NoProfile`: prevents PowerShell profiles from being loaded.
- `-Command`: executes the PowerShell command specified in the command line.

**Purpose:**

Allows PowerShell commands to be executed through CMD without manually opening an interactive PowerShell session.

This approach can be useful in corporate environments where direct access to the PowerShell console is restricted.

**Note:**

Running PowerShell through CMD does not guarantee that corporate security restrictions can be bypassed.

Security policies such as AppLocker, Windows Defender Application Control (WDAC), or other application restrictions may still prevent PowerShell from running.

The `-NoProfile` parameter does not disable security policies.

### 2. Get-WinEvent - Windows Event Log Analysis

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,1001,6008} -MaxEvents 20
```

`Get-WinEvent` is a PowerShell cmdlet used to retrieve events from Windows Event Logs.

It allows technicians to investigate errors, warnings, and system events recorded by Windows.

**Parameters:**

- `Get-WinEvent`: retrieves events from Windows Event Logs.
- `-FilterHashtable`: applies specific filters to the event search.
- `LogName='System'`: limits the search to the Windows System event log.
- `Id=41,1001,6008`: filters events based on the specified Event IDs.
- `-MaxEvents 20`: retrieves a maximum of 20 matching events.

**Purpose:**

Quickly identify events associated with system crashes, unexpected shutdowns, and possible BSOD occurrences.

### 3. Event ID 41 - Kernel-Power

Event ID 41 is recorded when Windows detects that the system restarted without a proper shutdown.

**Possible causes:**

- Sudden power loss.
- Forced computer shutdown.
- Hardware problems.
- Operating system crashes.
- Restarts following a Blue Screen of Death.

**Important:**

Event ID 41 does not directly identify the root cause of the problem.

It only indicates that Windows was not shut down correctly.

### 4. Event ID 1001 - BugCheck / Windows Error Reporting

Event ID 1001 can contain information related to system errors and Windows error reports.

When associated with the BugCheck provider, it may indicate that the computer restarted after a Blue Screen of Death.

**Potentially available information:**

- BugCheck error code.
- Parameters associated with the error.
- Memory dump file location.
- Crash-related information.

**Purpose:**

Retrieve technical information that can help identify the possible causes of a BSOD.

**Note:**

Not every Event ID 1001 indicates a Blue Screen of Death.

The event provider and message must also be examined.

### 5. Event ID 6008 - Unexpected Shutdown

Event ID 6008 is recorded when Windows detects that the previous system shutdown was unexpected.

**Possible causes:**

- Sudden shutdowns.
- Power interruptions.
- Operating system freezes.
- Forced shutdowns.
- Windows crashes.

**Purpose:**

Identify when an unexpected system shutdown occurred.

This event can be compared with other system events to reconstruct the timeline of a crash.

### 6. Select-Object - Selecting Event Information

```powershell
Select-Object TimeCreated, Id, ProviderName, Message
```

`Select-Object` allows specific properties to be selected from the retrieved events.

**Properties:**

| Property | Description |
|----------|-------------|
| `TimeCreated` | Date and time when the event was recorded. |
| `Id` | Numerical identifier of the event. |
| `ProviderName` | Name of the component that generated the event. |
| `Message` | Detailed description of the event. |

**Purpose:**

Display only the most relevant information for troubleshooting system crashes and unexpected shutdowns.

### 7. Format-List - Formatting the Results

```powershell
Format-List
```

`Format-List` displays object properties in a list format.

Unlike table formatting, each property is displayed on a separate line.

**Purpose:**

Improve the readability of event information, especially when error messages contain long descriptions.

### 8. Additional Batch Commands

| Command | Description |
|---------|-------------|
| `@echo off` | Hides command execution from the console output. |
| `title` | Changes the Command Prompt window title. |
| `echo` | Displays messages in the console. |
| `echo.` | Inserts an empty line. |
| `pause` | Keeps the console window open until a key is pressed. |

## How Does the Script Work?

The script performs the following operations:

1. Launches the Batch script through CMD.
2. Starts PowerShell without loading user profiles.
3. Queries the Windows System event log.
4. Filters events with IDs 41, 1001, and 6008.
5. Retrieves the latest 20 matching events.
6. Selects the event date, ID, provider, and message.
7. Displays the results in a readable list format.
8. Keeps the console window open for analysis.

## How to Execute

1. Copy the script into a text editor.
2. Save the file as `BSOD-Log-Analysis.bat`.
3. Right-click the file.
4. Select **Run as administrator**, if required.
5. Wait for the event search to complete.
6. Analyze the results displayed in the terminal.

## Common Use Cases

- Blue Screen of Death (BSOD) troubleshooting.
- Investigation of unexpected system restarts.
- Identification of abnormal system shutdowns.
- Hardware and software troubleshooting.
- Reconstruction of events preceding a system crash.

## Important Notes

- The script does not modify Windows configurations.
- It only retrieves information from Windows Event Logs.
- Some event logs may require administrator privileges.
- The retrieved events do not necessarily identify the root cause.
- Event ID 41 can also occur after a forced shutdown.
- Event ID 1001 must be analyzed together with its provider.
- The search is limited to the latest 20 matching events.
- The script does not directly analyze memory dump files.
- Corporate security restrictions regarding PowerShell execution must be respected.

## Troubleshooting Logs

Windows Event Log location:

```text
Windows Event Viewer > Windows Logs > System
```

Default Minidump directory:

```text
C:\Windows\Minidump\
```

Default memory dump file location:

```text
C:\Windows\MEMORY.DMP
```

When available, memory dump files can be analyzed using debugging tools such as WinDbg to investigate the underlying causes of a Blue Screen of Death.

The presence of Event IDs 41, 1001, or 6008 does not guarantee that a memory dump file was generated.
