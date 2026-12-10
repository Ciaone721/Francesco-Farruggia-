# Windows System Repair - DISM & SFC   [![<- Back](https://img.shields.io/badge/Back-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/EN_POWERSHELL.md)


## Description

This script automates the process of checking and repairing corrupted Windows system files using two built-in Windows utilities: DISM and SFC.

It can be useful when troubleshooting Windows errors, corrupted system files, or operating system instability.

## Script

```bat
@echo off

title Riparazione Windows - DISM + SFC

echo ============================================
echo RIPARAZIONE WINDOWS
echo ============================================
echo.

echo [1/2] Avvio DISM RestoreHealth...

DISM /Online /Cleanup-Image /RestoreHealth

echo.

echo [2/2] Avvio System File Checker...

sfc /scannow

echo.
echo ============================================
echo Operazione completata.
echo ============================================

pause
```

## Command Explanation

### 1. DISM - Windows Image Repair

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

DISM (Deployment Image Servicing and Management) is a Windows utility used to service and repair Windows images.

**Parameters:**

- `DISM`: Launches the Deployment Image Servicing and Management utility.
- `/Online`: Targets the currently running Windows operating system.
- `/Cleanup-Image`: Enables maintenance operations on the Windows image.
- `/RestoreHealth`: Scans the Windows component store for corruption and attempts to repair it.

**Purpose:**

Repairs corruption in the Windows component store, which contains files used by Windows to maintain and repair system components.

### 2. SFC - System File Checker

```cmd
sfc /scannow
```

SFC (System File Checker) is a Windows utility that scans protected system files and repairs corrupted or missing files.

**Parameters:**

- `sfc`: Launches the System File Checker utility.
- `/scannow`: Scans all protected system files and attempts to repair corrupted files.

**Purpose:**

Ensures the integrity of protected Windows system files by replacing corrupted files with valid copies when available.

### 3. Additional Batch Commands

| Command | Description |
|---------|-------------|
| `@echo off` | Hides command execution from the console output. |
| `title` | Changes the Command Prompt window title. |
| `echo` | Displays messages in the console. |
| `echo.` | Inserts an empty line. |
| `pause` | Keeps the console window open until a key is pressed. |

## Why Run DISM Before SFC?

DISM repairs the Windows component store, which SFC uses as a source for replacing corrupted system files.

Running DISM before SFC helps ensure that SFC has access to healthy replacement files.

## How to Execute

1. Copy the script into a text editor.
2. Save the file as `Windows-Repair.bat`.
3. Right-click the file.
4. Select **Run as administrator**.
5. Wait for DISM and SFC to complete.
6. Review the results displayed in the terminal.

## Common Use Cases

- Windows system file corruption.
- Windows Update errors related to component corruption.
- Unexpected Windows component failures.
- Operating system instability potentially caused by damaged system files.

## Important Notes

- Administrator privileges are required.
- The repair process may take several minutes.
- DISM may require an internet connection or an alternative repair source.
- Restarting Windows may be necessary after repairs.
- The script does not guarantee that all Windows problems will be resolved.
- The completion message does not necessarily indicate that both repairs succeeded.

## Troubleshooting Logs

DISM log location:

```text
C:\Windows\Logs\DISM\dism.log
```

SFC log location:

```text
C:\Windows\Logs\CBS\CBS.log
```

These logs can help identify errors if the repair process fails.
