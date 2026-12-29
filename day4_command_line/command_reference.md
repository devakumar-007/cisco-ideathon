# Day 4 – Windows Command Reference (Simple Guide)

**Student Profile:** 2nd-Year BTech IT  
**Program:** Cisco Ideathon 2026 – Challenge 48, Domain 3: Emerging Technologies  

On Windows, you mainly use **Command Prompt (CMD)** or **PowerShell**. Many basic commands look the same, though PowerShell actually maps short commands to full PowerShell *cmdlets*.

---

## 1. Ten Essential Windows Commands (CMD vs PowerShell)

| # | Command | What It Does (Simple English) | Command Prompt (CMD) | PowerShell Equivalent / Note |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `pwd` | Shows your **current folder** path | `cd` *(with no arguments)* | `pwd` *(alias for `Get-Location`)* |
| 2 | `dir` | Lists files and folders inside a folder | `dir` | `dir` or `ls` *(alias for `Get-ChildItem`)* |
| 3 | `cd` | **Changes directory** (moves into another folder) | `cd FolderName` *(use `cd /d D:\Path` to switch drives!)* | `cd FolderName` *(alias for `Set-Location`; switches drives directly)* |
| 4 | `mkdir` | **Creates** a new folder | `mkdir FolderName` (or `md`) | `mkdir FolderName` *(or `New-Item -ItemType Directory`)* |
| 5 | `rmdir` | **Removes/deletes** a folder | `rmdir FolderName` *(empty only; `/s` deletes non-empty — careful!)* | `rmdir` *(alias for `Remove-Item`; prompts if non-empty)* |
| 6 | `copy` | **Copies** a file (keeps the original) | `copy old.txt new.txt` | `copy` *(alias for `Copy-Item`)* |
| 7 | `move` | **Moves** (or renames) a file or folder | `move file.txt Folder\` | `move` *(alias for `Move-Item`)* |
| 8 | `del` | **Deletes** a file (**not sent to Recycle Bin!**) | `del file.txt` *(or `erase`)* | `del` *(alias for `Remove-Item`; add **`-WhatIf`** to preview safely!)* |
| 9 | `type` | **Displays text** inside a file | `type file.txt` | `type` or `cat` *(alias for `Get-Content`)* |
| 10 | `cls` | **Clears** the terminal screen | `cls` | `cls` or `clear` *(alias for `Clear-Host`)* |

> **Important Safety Rule:** `del` and `rmdir` in the terminal **permanently delete** files/folders instead of sending them to the Recycle Bin. Always double-check `pwd` and use `-WhatIf` in PowerShell before deleting anything!

---

## 2. Helpful Shortcut Paths
- `.` → The **current** folder you are inside.
- `..` → The **parent** folder (one level up). Example: `cd ..` goes back one folder.
- Tab key (`Tab`) → Auto-completes long file and folder names so you make fewer typos!

---

## 3. System Information Commands (Phase 4)

| Command | What Information It Displays |
| :--- | :--- |
| `whoami` | Your computer name and the currently logged-in Windows user account (`DOMAIN\username`). |
| `hostname` | The network name of your PC (used to identify it on a local network). |
| `ipconfig` | Your network adapters, IPv4/IPv6 addresses, Subnet Mask, and Default Gateway (router IP). |
| `systeminfo` | Detailed OS version, RAM, CPU, BIOS, manufacturer, model, hotfixes, and security features. |
| `tasklist` | Every currently running program/process, its Process ID (PID), session name, and RAM usage. |

> **Privacy Reminder:** Output from `ipconfig` and `systeminfo` contains IP addresses and Product IDs. Blur or redact them before uploading screenshots publicly.

---

## 4. Safe Command-Line Habits
1. Always check where you are (`pwd` or `cd`) before creating, moving, or deleting files.
2. Quote paths that contain spaces, e.g. `cd "My Documents"`.
3. Never copy-paste random `rmdir /s /q` or `Remove-Item -Recurse -Force` commands you do not understand.
4. Use `dir` before and after operations to verify your result.
