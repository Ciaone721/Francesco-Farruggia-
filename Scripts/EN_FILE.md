# Program Search - PowerShell File System Analysis [![<- Back](https://img.shields.io/badge/Back-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/EN_POWERSHELL.md)

## Description

This script allows technicians to search for programs, files, and directories within a selected Windows drive.

It uses PowerShell through Command Prompt (CMD) to perform a recursive search across the selected drive.

The script prompts the user to enter:

- The drive letter to search.
- The name of the program or file.
- A partial name to identify matching files and directories.

It can be useful when troubleshooting software installations, locating executable files, identifying application directories, or searching for files whose location is unknown.

## Script

```bat
@echo off

title Ricerca programma

powershell.exe -NoExit -NoProfile -ExecutionPolicy Bypass -Command "$disco = Read-Host 'Inserisci la lettera del disco (es. C, D, E)'; $disco = $disco.Trim().TrimEnd(':') + ':\'; if (-not (Test-Path $disco)) { Write-Host ('ERRORE: Il disco ' + $disco + ' non esiste') -ForegroundColor Red; return }; $nome = Read-Host 'Inserisci il nome del programma da cercare'; Write-Host ''; Write-Host ('Ricerca di *' + $nome + '* in ' + $disco + ' ...') -ForegroundColor Cyan; Write-Host ''; Get-ChildItem $disco -Recurse -ErrorAction SilentlyContinue | Where-Object { $_.Name -like ('*' + $nome + '*') } | Select-Object -ExpandProperty FullName"
```

## Command Explanation

### 1. Running PowerShell through CMD

```cmd
powershell.exe -NoExit -NoProfile -ExecutionPolicy Bypass -Command
```

This command launches Windows PowerShell directly from Command Prompt and executes the specified instructions.

**Parameters:**

- `powershell.exe`: launches Windows PowerShell.
- `-NoExit`: keeps the PowerShell session open after the command finishes.
- `-NoProfile`: prevents PowerShell profiles from being loaded.
- `-ExecutionPolicy Bypass`: requests that PowerShell execution policy restrictions are not applied to the current process.
- `-Command`: executes the specified PowerShell instructions.

**Purpose:**

Execute a PowerShell-based search through CMD without manually opening a PowerShell console.

**Important:**

The `-ExecutionPolicy Bypass` parameter should only be used when explicitly permitted by organizational security policies.

It does not bypass all Windows security restrictions, such as AppLocker or Windows Defender Application Control (WDAC).

For this script, which executes commands directly rather than loading a PowerShell script file, this parameter is generally unnecessary.

### 2. Read-Host - Drive Selection

```powershell
$disco = Read-Host 'Inserisci la lettera del disco (es. C, D, E)'
```

`Read-Host` is a PowerShell cmdlet used to request input from the user.

The entered value is stored in the `$disco` variable.

**Purpose:**

Allow the technician to select the drive where the search will be performed.

**Examples:**

```text
C
D
E
```

### 3. Trim and TrimEnd - Drive Path Formatting

```powershell
$disco = $disco.Trim().TrimEnd(':') + ':\'
```

This instruction formats the entered drive letter into a valid Windows drive path.

**Methods:**

- `Trim()`: removes leading and trailing spaces.
- `TrimEnd(':')`: removes any trailing colon.
- `+ ':\'`: appends the characters required to create a drive root path.

**Example:**

User input:

```text
C:
```

Result:

```text
C:\
```

**Purpose:**

Normalize the user input before starting the search.

### 4. Test-Path - Drive Verification

```powershell
if (-not (Test-Path $disco)) {
    Write-Host ('ERRORE: Il disco ' + $disco + ' non esiste') -ForegroundColor Red
    return
}
```

`Test-Path` verifies whether the specified path exists.

**Components:**

- `Test-Path`: checks whether a path exists.
- `-not`: reverses the result of the condition.
- `if`: executes instructions when the condition is true.
- `Write-Host`: displays a message in the console.
- `-ForegroundColor Red`: displays the message in red.
- `return`: stops the current command execution.

**Purpose:**

Prevent the search from starting when the selected drive does not exist or is unavailable.

### 5. Read-Host - Program Name

```powershell
$nome = Read-Host 'Inserisci il nome del programma da cercare'
```

This instruction requests the name of the program, file, or directory to search for.

The entered value is stored in the `$nome` variable.

**Examples:**

```text
chrome
```

```text
outlook
```

```text
acrobat
```

**Purpose:**

Allow technicians to search for files and directories using a full or partial name.

### 6. Write-Host - Search Status

```powershell
Write-Host ''
Write-Host ('Ricerca di *'*+ $nome + '* in ' + $disco + ' ...') -ForegroundColor Cyan
Write-Host ''
```

`Write-Host` displays information directly in the PowerShell console.

**Components:**

- `Write-Host ''`: inserts an empty line.
- `$nome`: contains the search term.
- `$disco`: contains the selected drive.
- `-ForegroundColor Cyan`: displays the status message in cyan.

**Purpose:**

Inform the technician about the search currently being performed.

### 7. Get-ChildItem - Recursive File System Search

```powershell
Get-ChildItem $disco -Recurse -ErrorAction SilentlyContinue
```

`Get-ChildItem` retrieves files and directories from a specified location.

**Parameters:**

- `Get-ChildItem`: retrieves files and directories.
- `$disco`: specifies the selected drive.
- `-Recurse`: searches through subdirectories recursively.
- `-ErrorAction SilentlyContinue`: suppresses non-terminating error messages and continues execution.

**Purpose:**

Search the selected drive and its accessible subdirectories.

**Important:**

Some directories may be inaccessible due to permission restrictions.

Because errors are suppressed, inaccessible directories may be skipped without displaying an error message.

### 8. Where-Object - Filtering Search Results

```powershell
Where-Object { $_.Name -like ('*' + $nome + '*') }
```

`Where-Object` filters the objects returned by `Get-ChildItem`.

**Components:**

- `Where-Object`: filters objects based on a condition.
- `$_`: represents the current object in the pipeline.
- `.Name`: retrieves the name of the file or directory.
- `-like`: compares values using wildcard patterns.
- `*`: represents zero or more characters.

**Example:**

Search term:

```text
chrome
```

Possible matching results:

```text
chrome.exe
GoogleChrome
chrome_proxy.exe
```

**Purpose:**

Identify files and directories whose names contain the specified search term.

### 9. Select-Object - Displaying Full Paths

```powershell
Select-Object -ExpandProperty FullName
```

`Select-Object` allows specific object properties to be selected.

**Parameters:**

- `Select-Object`: selects properties from the retrieved objects.
- `-ExpandProperty FullName`: outputs the complete path of each matching file or directory.

**Example output:**

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
C:\Users\User\AppData\Local\Google\Chrome
```

**Purpose:**

Display the complete location of each matching file or directory.

### 10. Additional Batch Commands

| Command | Description |
|---------|-------------|
| `@echo off` | Hides command execution from the console output. |
| `title` | Changes the Command Prompt window title. |

## How Does the Script Work?

The script performs the following operations:

1. Launches the Batch script through CMD.
2. Starts Windows PowerShell.
3. Requests the drive letter from the user.
4. Converts the entered value into a valid drive path.
5. Verifies that the selected drive exists.
6. Requests the program or file name.
7. Performs a recursive search across the selected drive.
8. Filters files and directories based on the entered name.
9. Displays the full paths of matching results.
10. Keeps the PowerShell window open after execution.

## How to Execute

1. Copy the script into a text editor.
2. Save the file as `Program-Search.bat`.
3. Double-click the file to execute it.
4. Enter the drive letter to search.
5. Enter the program or file name.
6. Wait for the search to complete.
7. Review the matching paths displayed in the console.

Administrator privileges may be required to access certain protected directories.

## Common Use Cases

- Locating installed application files.
- Finding executable files.
- Identifying application installation directories.
- Searching for missing files.
- Troubleshooting software installation issues.
- Locating application components.
- Investigating software remnants after uninstallation.

## Important Notes

- The script does not modify or delete files.
- It performs a read-only search.
- The search may take several minutes depending on the drive size.
- Some directories may be inaccessible without administrator privileges.
- Inaccessible directories may be skipped without displaying errors.
- The search includes both files and directories.
- Hidden and system files are not explicitly included in the search.
- The script does not search file contents.
- Matching a filename does not necessarily mean that the associated program is installed.
- The script does not use Windows Search indexing.
- An empty search term may produce a very large number of results.
- The selected drive should be validated before executing the search.

## Troubleshooting

### No Results Found

If the script does not return any results:

1. Verify that the correct drive was selected.
2. Check the spelling of the search term.
3. Try searching with a shorter or partial name.
4. Verify that the files are accessible.
5. Consider whether the files may be hidden or located on another drive.

### Access Denied

Some directories may require elevated privileges.

The script uses:

```powershell
-ErrorAction SilentlyContinue
```

This suppresses non-terminating error messages.

As a result, some inaccessible directories may be skipped without notification.

### Search Takes Too Long

Recursive searches across large drives may require significant time.

To improve performance, technicians can limit the search to specific directories.

**Example:**

```powershell
Get-ChildItem "C:\Program Files" -Recurse -ErrorAction SilentlyContinue
```

This searches only within the Program Files directory and its subdirectories.
