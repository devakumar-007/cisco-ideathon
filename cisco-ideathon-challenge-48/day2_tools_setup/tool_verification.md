# Day 2 – Tool Verification Results

**Student Profile:** 2nd-Year BTech IT  
**Program:** Cisco Ideathon 2026 – Challenge 48, Domain 3: Emerging Technologies  
**Date Checked:** 2026-12-29  
**Machine:** `LAPTOP-OOVTGNRQ` (HP Victus Gaming Laptop 15-fb3xxx, Windows 11 Home Single Language, Build 26300)

> **Important:** No tools were reinstalled or modified automatically. Every result below comes from actual read-only checks on your Windows computer.

---

## 1. Environment Check Summary

| Tool | Status | Version / Path | Action Needed |
| :--- | :---: | :--- | :--- |
| **Google Antigravity IDE** | Installed | `2.3.1.0` (`C:\Users\Devakumar\AppData\Local\Programs\Antigravity\Antigravity.exe`) | None — do not reinstall |
| **Python** | **Missing** | Windows Store stub only (`C:\Users\Devakumar\AppData\Local\Microsoft\WindowsApps\python.exe`) | **Install from https://www.python.org/downloads/** (check *"Add python.exe to PATH"*) |
| **Git** | Installed & Verified | `git version 2.53.0.windows.1` (`C:\Program Files\Git\cmd\git.exe`) | None — do not reinstall |
| **Web Browser** | Installed | Chrome `159.0.8154.113`, Edge `159.0.4402.78`, Brave `159.1.101.68` | None — do not reinstall |
| **Windows Terminal** | Installed & Verified | `1.25.3551.0` (`Microsoft.WindowsTerminal`) | None — do not reinstall |
| **Command Prompt** | Installed & Verified | `C:\windows\system32\cmd.exe` | None — built into Windows |

---

## 2. Verification Commands & What They Do

### `python --version`
- **What it does:** Asks Windows to run Python and print the installed version number.
- **Actual Output:**
  ```text
  Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings > Apps > Advanced app settings > App execution aliases.
  ```
- **Exit Code:** `1`
- **Result:** **FAILED — Python is not installed.** (After you install Python from python.org, we will run `python --version` again to verify.)

---

### `git --version`
- **What it does:** Checks whether Git is installed and prints the Git version number.
- **Actual Output:**
  ```text
  git version 2.53.0.windows.1
  ```
- **Exit Code:** `0`
- **Result:** **PASS**

---

### `whoami`
- **What it does:** Prints the Windows computer name and current logged-in user account name.
- **Actual Output:**
  ```text
  laptop-oovtgnrq\devakumar
  ```
- **Exit Code:** `0`
- **Result:** **PASS**

---

### `hostname`
- **What it does:** Prints the network name (host name) of your computer.
- **Actual Output:**
  ```text
  LAPTOP-OOVTGNRQ
  ```
- **Exit Code:** `0`
- **Result:** **PASS**

---

### `systeminfo`
- **What it does:** Displays detailed hardware, operating system, RAM, processor, BIOS, and security information about your Windows PC.
- **Actual Output (Key Fields — Privacy-Sensitive IDs Redacted):**
  ```text
  Host Name:                     LAPTOP-OOVTGNRQ
  OS Name:                       Microsoft Windows 11 Home Single Language
  OS Version:                    10.0.26300 N/A Build 26300
  OS Manufacturer:               Microsoft Corporation
  OS Configuration:              Standalone Workstation
  Registered Owner:              Devakumar
  Registered Organization:       HP
  Product ID:                    [REDACTED for data privacy]
  Original Install Date:         20-11-2026, 10.45.00 AM
  System Boot Time:              21-12-2026, 3.56.25 PM
  System Manufacturer:           HP
  System Model:                  Victus by HP Gaming Laptop 15-fb3xxx
  System Type:                   x64-based PC
  Processor(s):                  AMD64 Family 25 Model 124 Stepping 0 AuthenticAMD ~2497 Mhz
  BIOS Version:                  AMI F.15, 27-04-2026
  Time Zone:                     (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
  Total Physical Memory:         15,599 MB (~16 GB)
  Available Physical Memory:     2,485 MB
  Domain:                        WORKGROUP
  Hotfix(s):                     4 Hotfix(s) Installed (KB5137299, KB5121794, KB5143899, KB5135565)
  Network Card(s):               Realtek Gaming GbE (disconnected), Realtek 8852BE-VT Wi-Fi 6 (connected), TAP-Windows V9 (McAfee VPN, disconnected)
  IP address(es) / DHCP Server:  [REDACTED for data privacy]
  Virtualization-based security: Running (Secure Boot, DMA Protection, HVCI, Secure Launch)
  ```
- **Exit Code:** `0`
- **Result:** **PASS**

> **Data Privacy Tip:** Your Product ID and IP addresses were redacted above so you can safely share this file in a GitHub repo or presentation. Avoid posting unredacted `systeminfo` screenshots publicly.

---

## 3. Additional Python Search Check
To be completely sure Python was not simply missing from `PATH`, the following locations were also checked:
- `%LOCALAPPDATA%\Programs\Python` — Not found
- `C:\Python*` — Not found
- `C:\Program Files\Python*` and `C:\Program Files (x86)\Python*` — Not found
- `%USERPROFILE%\anaconda3\python.exe` / `%USERPROFILE%\miniconda3\python.exe` — Not found
- `%USERPROFILE%\.pyenv` — Not found
- `py` launcher command — Not recognized
