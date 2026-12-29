# Day 2 – Setup Notes & Installation Guidance

**Student Profile:** 2nd-Year BTech IT  
**Program:** Cisco Ideathon 2026 – Challenge 48, Domain 3: Emerging Technologies  
**Date:** 2026-12-29

---

## 1. What Is Already Ready (Do Not Reinstall)
- **Google Antigravity IDE** (`2.3.1.0`) is installed and working.
- **Git** (`2.53.0.windows.1`) is installed and verified via `git --version`.
- **Web Browsers:** Google Chrome (`159.0.8154.113`), Microsoft Edge (`159.0.4402.78`), and Brave (`159.1.101.68`) are all installed.
- **Windows Terminal** (`1.25.3551.0`) and **Command Prompt** (`cmd.exe`) are installed and ready.

---

## 2. What Needs Installation: Python
Python was **not** detected on your PC. Only the Windows Store redirect shortcut exists.

### Safe Official Installation Steps (You Stay in Control)
1. Open your browser and go to the official Python website:  
   **https://www.python.org/downloads/**
2. Click the button to download the latest **Python 3 for Windows** installer (64-bit).
3. Run the downloaded `.exe` installer.
4. **VERY IMPORTANT:** On the first screen of the installer, tick the checkbox at the bottom:
   - `[x]` **Add python.exe to PATH**
5. Click **Install Now** and wait for it to finish.
6. Close and reopen **Windows Terminal** (so it reloads the new `PATH`).
7. Run these commands to verify:
   ```powershell
   python --version
   pip --version
   ```
8. Tell me once you finish, and I will re-verify Python and update `tool_verification.md` and `day2_report.md` with the real version!

> **Note:** No system-level installation was performed by me because system changes require your permission. If you want me to help install Python via `winget` instead, just reply confirming your permission.

---

## 3. Errors Encountered During Checks & How They Were Solved

| Issue | What Happened | Cause | Solution / Status |
| :--- | :--- | :--- | :--- |
| `python --version` failed | Error: *"The file cannot be accessed by the system"* (restricted mode), then *"Python was not found..."* (normal check) | `WindowsApps\python.exe` is only a Microsoft Store app execution alias—real Python is not installed yet. | Install Python manually from https://www.python.org/downloads/ (tick **Add python.exe to PATH**), then re-verify. |
| `systeminfo` failed initially | Error: *"The user name or password is incorrect."* | Initial check ran in restricted mode without full WMI/user query access. | Re-ran the read-only `systeminfo` check with full access and captured real output. |
| `Get-AppxPackage` failed initially | Error: *"Access is denied."* | Restricted mode blocks AppX package queries. | Re-ran the read-only query and confirmed `Microsoft.WindowsTerminal` `1.25.3551.0`. |

---

## 4. Simple Tip About Laptop Memory (Optional Observation)
From `systeminfo`, your laptop has **15,599 MB (~16 GB)** of RAM, and **2,485 MB** was free during the check because several apps were open. Closing unused browser tabs when coding will keep your laptop fast and smooth!

---

## 5. Git Reference Links (Already Installed — For Future Reference Only)
- Git official site: https://git-scm.com/downloads *(not needed—already installed at `2.53.0.windows.1`)*
- Windows Terminal official link: https://aka.ms/terminal *(not needed—already installed at `1.25.3551.0`)*
