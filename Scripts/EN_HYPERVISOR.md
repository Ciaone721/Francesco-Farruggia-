# Hypervisor BSOD Troubleshooting - Enabling and Disabling Windows Hypervisor [![<- Back](https://img.shields.io/badge/Back-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/EN_POWERSHELL.md)

## Description

These scripts were developed following several real-world troubleshooting cases involving Blue Screens of Death (BSOD) potentially associated with the Windows Hypervisor.

When investigating operating system instability, it can be useful to determine whether the Hypervisor is involved in system crashes.

The scripts allow technicians to modify the Windows Hypervisor startup configuration using the built-in Boot Configuration Data Editor (`bcdedit`).

Two operations are available:

- **Enable Hypervisor:** Configures Windows to automatically launch the Hypervisor during system startup.
- **Disable Hypervisor:** Prevents the Hypervisor from launching during the Windows boot process.

These tools can be used during troubleshooting to determine whether the Hypervisor configuration affects system stability.

**Important:** Disabling the Hypervisor is not a universal solution for BSOD errors and may affect virtualization and security features.

## Scripts

### 1. Enable Hypervisor

```bat
@echo off

title Attivazione Hypervisor

color 0A

echo ========================================
echo ATTIVAZIONE HYPERVISOR
echo ========================================
echo.

bcdedit /set hypervisorlaunchtype auto

echo.

echo Operazione completata.

echo RIAVVIARE IL PC per applicare la modifica.

echo.

pause
```

### 2. Disable Hypervisor

```bat
@echo off

title Disattivazione Hypervisor

echo ========================================
echo DISATTIVAZIONE HYPERVISOR
echo ========================================
echo.

bcdedit /set hypervisorlaunchtype off

echo.

echo Operazione completata.

echo RIAVVIARE IL PC per applicare la modifica.

echo.

pause
```

## Command Explanation

### 1. BCDEdit - Boot Configuration Data Editor

```cmd
bcdedit
```

`bcdedit` is a built-in Windows command-line utility used to view and modify the operating system's Boot Configuration Data (BCD).

It allows technicians to manage various settings related to the Windows boot process.

**Purpose:**

Modify the Windows Hypervisor startup configuration without manually accessing advanced Windows settings.

**Important:**

BCDEdit modifies parameters that can affect the operating system's startup process.

Administrator privileges are required, and any changes should be carefully reviewed before execution.

### 2. Enabling the Hypervisor

```cmd
bcdedit /set hypervisorlaunchtype auto
```

This command configures Windows to automatically launch the Hypervisor during the operating system startup process.

**Parameters:**

- `bcdedit`: Launches the Boot Configuration Data Editor.
- `/set`: Modifies a parameter in the boot configuration.
- `hypervisorlaunchtype`: Specifies the Hypervisor startup behavior.
- `auto`: Configures the Hypervisor to launch automatically.

**Purpose:**

Restore automatic startup of the Windows Hypervisor.

This command can be useful when the Hypervisor was previously disabled for diagnostic purposes.

**Note:**

Setting `hypervisorlaunchtype` to `auto` does not automatically install Hyper-V or enable all virtualization features.

Hypervisor functionality also depends on the operating system configuration, installed Windows features, and hardware support.

### 3. Disabling the Hypervisor

```cmd
bcdedit /set hypervisorlaunchtype off
```

This command modifies the Windows boot configuration to prevent the Hypervisor from launching.

**Parameters:**

- `bcdedit`: Launches the Boot Configuration Data Editor.
- `/set`: Modifies a boot configuration parameter.
- `hypervisorlaunchtype`: Identifies the Hypervisor startup setting.
- `off`: Disables Hypervisor startup.

**Purpose:**

Determine whether the Windows Hypervisor may be involved in operating system instability.

Disabling the Hypervisor can be used as a temporary diagnostic test when investigating BSOD errors potentially associated with virtualization.

**Important:**

Disabling the Hypervisor may affect the following Windows features:

- Hyper-V.
- Windows Sandbox.
- Windows Subsystem for Linux 2 (WSL2).
- Windows Subsystem for Android, where available.
- Virtual Machine Platform.
- Virtualization-Based Security (VBS).
- Certain Credential Guard configurations.
- Certain Memory Integrity (HVCI) configurations.

Before applying this modification, technicians should verify which features are currently used by the computer.

## Why Modify the Hypervisor Configuration?

The Windows Hypervisor is a component that enables virtualized environments and supports several operating system security features.

Under certain circumstances, problems involving drivers, firmware, hardware, or virtualization components may contribute to system instability.

During BSOD troubleshooting, temporarily modifying the Hypervisor configuration can help determine whether the issue is related to its operation.

**Example troubleshooting scenario:**

1. A computer experiences recurring Blue Screens of Death.
2. Initial log analysis suggests a possible Hypervisor-related issue.
3. Relevant Event IDs and available memory dump files are collected.
4. The technician verifies which Windows features depend on the Hypervisor.
5. If authorized, Hypervisor startup is temporarily disabled.
6. The computer is restarted.
7. The technician monitors whether the issue occurs again.
8. The original Hypervisor configuration is restored after testing.

**Note:**

If the issue does not occur after disabling the Hypervisor, this does not automatically prove that the Hypervisor is the root cause.

Additional troubleshooting is required to identify the component responsible for the crash.

## Checking the Hypervisor Configuration

To check the current Hypervisor startup configuration, use:

```cmd
bcdedit /enum {current}
```

This command displays the boot configuration settings associated with the currently running Windows installation.

The output may contain:

```text
hypervisorlaunchtype    Auto
```

Or:

```text
hypervisorlaunchtype    Off
```

**Interpretation:**

| Value | Description |
|-------|-------------|
| `Auto` | Windows is configured to automatically launch the Hypervisor. |
| `Off` | Windows is configured not to launch the Hypervisor. |

**Important:**

This command checks the configured startup behavior, not necessarily whether the Hypervisor is currently running.

## Additional Batch Commands

| Command | Description |
|---------|-------------|
| `@echo off` | Hides command execution from the console output. |
| `title` | Changes the Command Prompt window title. |
| `color 0A` | Sets the console background to black and the text color to green. |
| `echo` | Displays messages in the console. |
| `echo.` | Inserts an empty line. |
| `pause` | Keeps the console window open until a key is pressed. |

## How Do the Scripts Work?

### Enabling the Hypervisor

The script performs the following operations:

1. Launches the Batch script through CMD.
2. Changes the Command Prompt window title.
3. Sets the console color.
4. Executes BCDEdit.
5. Sets `hypervisorlaunchtype` to `auto`.
6. Displays a completion message.
7. Requests a computer restart.

### Disabling the Hypervisor

The script performs the following operations:

1. Launches the Batch script through CMD.
2. Changes the Command Prompt window title.
3. Executes BCDEdit.
4. Sets `hypervisorlaunchtype` to `off`.
5. Displays a completion message.
6. Requests a computer restart.

## How to Execute

### Enable Hypervisor

1. Copy the activation script into a text editor.
2. Save the file as `Hypervisor-Enable.bat`.
3. Right-click the file.
4. Select **Run as administrator**.
5. Verify that BCDEdit completed the operation successfully.
6. Restart Windows to apply the modification.

### Disable Hypervisor

1. Copy the deactivation script into a text editor.
2. Save the file as `Hypervisor-Disable.bat`.
3. Verify that the modification is authorized and compatible with the Windows features currently in use.
4. Right-click the file.
5. Select **Run as administrator**.
6. Verify that BCDEdit completed the operation successfully.
7. Restart Windows to apply the modification.

## Common Use Cases

- Troubleshooting BSOD errors potentially associated with the Windows Hypervisor.
- Investigating virtualization-related issues.
- Diagnosing compatibility problems between drivers and virtualization components.
- Investigating operating system instability.
- Performing diagnostic tests involving Hyper-V.
- Restoring the original Hypervisor configuration after temporary troubleshooting changes.

## Important Notes

- Administrator privileges are required.
- Changes require a computer restart.
- Disabling the Hypervisor may affect virtualization and security features.
- The original configuration should be recorded before making modifications.
- Changes must be authorized in corporate environments.
- Disabling the Hypervisor does not guarantee that BSOD errors will be resolved.
- The scripts do not directly analyze memory dump files.
- The scripts do not automatically identify the root cause of system crashes.
- Completion messages are displayed even if BCDEdit returns an error.
- The actual command output must be checked before considering the operation successful.
- If BitLocker or Device Encryption is enabled, verify organizational procedures and ensure the recovery key is available before modifying boot settings.

## Troubleshooting

### Access Denied

If the command returns an error related to insufficient privileges:

1. Close the Command Prompt window.
2. Open Command Prompt as administrator.
3. Execute the command again.

BCDEdit requires elevated privileges to modify boot configuration settings.

### Changes Are Not Applied

If the Hypervisor configuration does not appear to have changed:

1. Verify that the command was executed correctly.
2. Review the BCDEdit output.
3. Restart the computer.
4. Check the boot configuration again.

Verification command:

```cmd
bcdedit /enum {current}
```

### BSOD Errors Continue to Occur

If the issue persists after modifying the Hypervisor configuration:

1. Review Windows System Event Logs.
2. Check available BugCheck error codes.
3. Analyze available Minidump files.
4. Verify system drivers and firmware.
5. Restore the original Hypervisor configuration.
6. Continue with additional diagnostic procedures.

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

Memory dump files can be analyzed using debugging tools such as WinDbg to investigate possible causes of BSOD errors.

Memory dump analysis is particularly important when distinguishing Hypervisor-related crashes from issues caused by other system components.
