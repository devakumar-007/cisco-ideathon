# Day 2 Report – Development Tools Setup & Digital Safety

**Student Profile:** 2nd-Year BTech IT  
**Competition:** Cisco Ideathon 2026 – Challenge 48  
**Domain:** Domain 3 – Emerging Technologies  
**Date:** 2026-12-29  
**Overall Status:** Partially Complete — Python Installation & Re-verification Pending

> **Honesty Note:** No installation is claimed without verification. Python is currently **not installed**, so it is clearly marked as pending.

---

## 1. Tools Checked

| Tool | Status | Actual Version / Location | Reinstall Needed? |
| :--- | :---: | :--- | :---: |
| Google Antigravity IDE | Installed | `2.3.1.0` (`C:\Users\Devakumar\AppData\Local\Programs\Antigravity\Antigravity.exe`) | No |
| Python | **Not Installed** | Windows Store stub only (`WindowsApps\python.exe`) | **Yes — install from python.org** |
| Git | Installed & Verified | `git version 2.53.0.windows.1` (`C:\Program Files\Git\cmd\git.exe`) | No |
| Web Browser | Installed | Google Chrome `159.0.8154.113`, Microsoft Edge `159.0.4402.78`, Brave `159.1.101.68` | No |
| Windows Terminal | Installed & Verified | `Microsoft.WindowsTerminal` `1.25.3551.0` | No |
| Command Prompt | Installed & Verified | `C:\windows\system32\cmd.exe` | No |

---

## 2. Tools Installed During This Session
- **None yet.** No system-level changes were made without your permission.
- **Pending user action / approval:** Install Python 3 from https://www.python.org/downloads/ (checking **Add python.exe to PATH**), then verify with `python --version`.

---

## 3. Verification Commands & Actual Outputs

| Command | Purpose (Simple English) | Actual Output | Status |
| :--- | :--- | :--- | :---: |
| `python --version` | Shows installed Python version | `Python was not found; run without arguments to install from the Microsoft Store, or disable this shortcut from Settings > Apps > Advanced app settings > App execution aliases.` | **Pending / Missing** |
| `git --version` | Shows installed Git version | `git version 2.53.0.windows.1` | **PASS** |
| `whoami` | Shows PC name and logged-in user | `laptop-oovtgnrq\devakumar` | **PASS** |
| `hostname` | Shows your computer's network name | `LAPTOP-OOVTGNRQ` | **PASS** |
| `systeminfo` | Shows OS, CPU, RAM, BIOS, network, and security info | Windows 11 Home Single Language (`10.0.26300 Build 26300`), HP Victus 15-fb3xxx, AMD64 ~2497 MHz, 15,599 MB RAM, VBS Running. *(Product ID & IP redacted — see [tool_verification.md](./tool_verification.md).)* | **PASS** |

---

## 4. Digital Safety Concepts Covered
Detailed explanations and self-check items are documented in [digital_safety_checklist.md](./digital_safety_checklist.md):
1. Password security (long, unique passphrases; password managers)
2. Two-factor authentication (2FA / authenticator apps)
3. Phishing identification (checking sender, links, urgency red flags)
4. Malware prevention (Windows Security active, avoiding cracked software)
5. Safe downloads (official `https://` websites only)
6. Software updates (patching known vulnerabilities)
7. Data privacy (redacting Product IDs, IP addresses, API keys, and passwords)

---

## 5. Errors and Solutions
1. **`python --version` failed:** Only the Windows Store shortcut exists; real Python is not installed. **Solution:** Install Python 3 from https://www.python.org/downloads/ with **Add python.exe to PATH** enabled, then re-run `python --version`.
2. **`systeminfo` returned `ERROR: The user name or password is incorrect.` in restricted mode:** Resolved by re-running the read-only check outside the restricted environment.
3. **`Get-AppxPackage` returned `Access is denied.` in restricted mode:** Resolved by re-running the read-only query, confirming Windows Terminal `1.25.3551.0`.

Full troubleshooting notes are saved in [setup_notes.md](./setup_notes.md).

---

## 6. Related Project Files
- [tool_verification.md](./tool_verification.md)
- [digital_safety_checklist.md](./digital_safety_checklist.md)
- [setup_notes.md](./setup_notes.md)
- [day2_report.md](./day2_report.md) *(this report)*

> *Reminder: Day 1 baseline files are still saved untouched in `../day1_baseline/` with status Pending until you complete the quiz.*

---

## 7. Evidence & Screenshot Checklist
- [ ] Screenshot of the `day2_tools_setup` folder showing all 4 files (`tool_verification.md`, `digital_safety_checklist.md`, `setup_notes.md`, `day2_report.md`).
- [ ] Screenshot of terminal running `git --version`, `whoami`, and `hostname`.
- [ ] Screenshot of `python --version` showing Python missing **before** install (optional, shows honest troubleshooting).
- [ ] Screenshot of Python installer with **"Add python.exe to PATH"** checked during installation.
- [ ] Screenshot of terminal running `python --version` **after** installation (once installed and verified).
- [ ] Screenshot of `systeminfo` (blur/hide Product ID and IP addresses before sharing publicly!).
- [ ] Screenshot of completed `digital_safety_checklist.md` after ticking your personal safety items.
- [ ] Screenshot of final updated `day2_report.md`.
