# Final Week 1 Learning Report – Cisco Ideathon 2026 (Challenge 48)

**Participant Profile:** 2nd-Year BTech IT Student  
**Competition:** Cisco Ideathon 2026 – Challenge 48  
**Domain:** Domain 3 – Emerging Technologies  
**Report Date:** 2026-12-29  
**Overall Week 1 Status:** Documentation & Environment Audit Complete — Python Install, Student Exercises & Screenshots Pending

> **Integrity Statement:** Every tool version, file count, and command output in this report is verified from the actual Windows system (`LAPTOP-OOVTGNRQ`). No unattempted quiz answers, scores, installations, or screenshot files are claimed as completed.

---

## 1. Introduction
This Week 1 report summarizes the setup, learning modules, verified tool checks, reference demonstrations, challenges, and remaining action items for **Cisco Ideathon 2026 – Challenge 48 (Domain 3: Emerging Technologies)**. The goal of Week 1 was to establish reliable computer fundamentals, digital safety habits, command-line readiness, and organized project documentation before diving into Python coding and emerging tech prototypes in Week 2.

---

## 2. Baseline Assessment (Day 1)
- **Files Prepared (`day1_baseline/`):** `computing_assessment.md`, `digital_safety_assessment.md`, `technology_knowledge.md`, `day1_report.md`.
- **Scope Prepared:** 10 computing questions, 5 digital safety questions, and 5 emerging technology awareness questions (AI, IoT, Cloud, Cybersecurity, Blockchain).
- **Actual Completion Status:** **0 / 20 answered — Pending.** Scores and knowledge-gap analysis will be filled in honestly once the student attempts the assessment.

---

## 3. Development Tools Setup (Day 2)
Read-only verification was performed on Windows 11 Home Single Language (`Build 26300`, HP Victus `15-fb3xxx`, `15,599 MB` RAM, AMD64 ~2497 MHz). No existing tools were reinstalled unnecessarily, and no system-level changes were executed without user permission.

| Tool | Status | Actual Version / Details |
| :--- | :---: | :--- |
| Google Antigravity IDE | Installed | `2.3.1.0` |
| Git | Installed & Verified | `git version 2.53.0.windows.1` |
| Web Browsers | Installed | Chrome `159.0.8154.113`, Edge `159.0.4402.78`, Brave `159.1.101.68` |
| Windows Terminal | Installed & Verified | `Microsoft.WindowsTerminal` `1.25.3551.0` |
| Command Prompt | Installed & Verified | `C:\windows\system32\cmd.exe` |
| **Python** | **Missing (Pending)** | Only Windows Store app execution alias exists; official install needed from https://www.python.org/downloads/ (*check "Add python.exe to PATH"*). |

---

## 4. Digital Safety
A beginner-friendly learning guide and personal checklist were created in `day2_tools_setup/digital_safety_checklist.md`, covering 7 essential topics:
1. Password security (long, unique passphrases & password managers)
2. Two-factor authentication (2FA / authenticator apps)
3. Phishing identification (checking sender address, links, and urgency traps)
4. Malware prevention (keeping Windows Security active, avoiding cracked software)
5. Safe downloads (official `https://` websites only)
6. Software updates (patching security vulnerabilities)
7. Data privacy (redacting Product IDs, IP addresses, API keys, and passwords from shared files/screenshots)

*Note:* The personal tick-box items remain unchecked until the student completes them on their own accounts.

---

## 5. Computer Hardware Fundamentals (Day 3)
Study guide saved in `day3_computer_fundamentals/hardware_basics.md`, explaining 9 core components with simple real-world analogies and comparison tables:
- **CPU** (brain / chef), **RAM** (temporary desk), **ROM** (startup manual), **HDD** (spinning disk storage), **SSD** (fast flash storage), **Motherboard** (city roads connecting parts), **GPU** (graphics & AI math processor), **Input devices** (keyboard, mouse, mic), and **Output devices** (monitor, speakers, printer).

---

## 6. Operating System Fundamentals (Day 3)
Study guide saved in `day3_computer_fundamentals/operating_system_basics.md`, covering:
- What an operating system does (resource coordinator / hotel manager analogy).
- **Windows vs Linux vs macOS** comparison table (cost, devices, typical strengths).
- Four core OS responsibilities: **Process management**, **Memory management**, **File systems** (`NTFS`, `ext4`, `APFS`), and **Device drivers**.

---

## 7. File Management (Day 3)
Guide saved in `day3_computer_fundamentals/file_management.md`, explaining:
- Creating, copying, renaming, moving, and safely deleting files/folders (including PowerShell `-WhatIf` preview).
- Common file extensions (`.txt`, `.md`, `.py`, `.html`, `.pdf`, `.png`, `.zip`, `.exe`).
- Clean project folder layout rules (lowercase names, underscores, `docs/`, `src/`, `assets/`, `backup/`).
- **Mentor Reference Demo:** Verified `sample_project/` directory demonstrating copy, rename, move, `-WhatIf` delete preview, and safe removal of only `temp_delete_me.txt`.

---

## 8. Command-Line Skills (Day 4)
Guides and real verified outputs saved in `day4_command_line/`:
- **10 Essential Commands (CMD vs PowerShell):** `pwd`, `dir`, `cd`, `mkdir`, `rmdir`, `copy`, `move`, `del`, `type`, `cls`.
- **5 System Info Commands:** `whoami` (`laptop-oovtgnrq\devakumar`), `hostname` (`LAPTOP-OOVTGNRQ`), `ipconfig` *(IPs redacted)*, `systeminfo` *(Product ID & IPs redacted)*, and `tasklist` (`335` lines total).
- **Mentor Reference Demo:** Verified `Cisco_Practice/` directory (`Documents`, `Projects`, `Reports`, `Evidence`) with `welcome.txt`, `welcome_copy.txt`, and moved `draft_report.txt`. No destructive commands (`del`, `rmdir`) were executed without permission.

---

## 9. Practical Exercises Completed

> **Honest Status:** Reference demos were run by the assistant to verify commands, while **all student-attempted exercises remain Pending**:

| Module | Assigned | Completed by Student | Status |
| :--- | :---: | :---: | :--- |
| Day 1 – Baseline Assessment | 20 questions | **0 / 20** | Pending |
| Day 3 – Hardware Questions | 5 questions | **0 / 5** | Pending |
| Day 3 – Operating System Questions | 5 questions | **0 / 5** | Pending |
| Day 3 – File-Management Exercises | 5 exercises | **0 / 5** | Pending |
| Day 4 – Command-Line Exercises | 10 exercises | **0 / 10** | Pending |
| **Total** | **45 tasks** | **0 / 45** | **Pending** |

---

## 10. Challenges Faced
1. **Python not installed:** `python --version` returned only the Microsoft Store redirect message; no Python installation existed in standard folders.
2. **Restricted sandbox limitations on WMI/AppX checks:** `systeminfo`, `Get-AppxPackage`, and `tasklist` initially failed or hung inside the restricted environment.
3. **Unattempted student exercises & missing screenshots:** Prompts moved rapidly from Day 1 to Day 5 before quiz answers, independent practice, Python installation, or screenshot captures were completed.
4. **Duplicate top-level folders:** Original Day 1–4 folders sit outside `cisco-ideathon-challenge-48/` because deleting requires explicit user permission.

---

## 11. Solutions
1. **Python guidance:** Documented exact official download steps (`https://www.python.org/downloads/` + tick *Add python.exe to PATH*) without falsely claiming installation.
2. **Verification retries:** Re-ran only the blocked read-only commands (`systeminfo`, `Get-AppxPackage`, `tasklist`) with full read-only access to record genuine system outputs.
3. **Honest documentation:** Marked every unattempted quiz, exercise, and screenshot clearly as **Pending** rather than inventing fake results.
4. **Safe organization:** Copied (never deleted!) all Day 1–4 files into `cisco-ideathon-challenge-48/` and asked the user before deleting any original folders.
5. **Data privacy:** Redacted Product IDs and IP addresses across all saved reports and command outputs.

---

## 12. Skills Gained (Documentation & Concepts Prepared)
- Structuring a multi-day hackathon project folder cleanly (`README.md`, `project_log.md`, daily folders, `evidence/`).
- Understanding Windows dev tool verification and how to spot a Microsoft Store stub vs a real Python install.
- Applying privacy-first documentation habits (redacting IP addresses & Product IDs, keeping secrets out of Git).
- Core foundations in hardware, operating systems, file organization, and CMD vs PowerShell navigation.
- *Hands-on fluency will solidify once the student completes the pending Python install and 45 exercises!*

---

## 13. Next Week's Learning Plan (Week 2 Roadmap)
1. **Finish Week 1 Pending Items First:**
   - Install Python 3 from `https://www.python.org/downloads/` and verify `python --version` & `pip --version`.
   - Complete Day 1 baseline quiz (20 Qs), Day 3 exercises (15), and Day 4 CLI exercises (10).
   - Capture & organize screenshots inside `evidence/`.
2. **Python Programming Basics:** Variables, data types, conditions, loops, functions, and reading/writing files.
3. **Git & GitHub Workflow:** `git init`, `git status`, `git add`, `git commit`, `.gitignore` (never commit secrets!), and pushing the project repo safely.
4. **Emerging Technologies Exploration (Domain 3):** Pick a specific Challenge 48 problem statement and map how AI, IoT, Cloud, Cybersecurity, or Blockchain could solve it simply.

---

## 14. Evidence Checklist
Organized folders are ready inside `cisco-ideathon-challenge-48/evidence/` (see [evidence_index.md](../evidence/evidence_index.md)).

- [ ] `evidence/day1_screenshots/` — Baseline folder, questions, student answers, and graded `day1_report.md`.
- [ ] `evidence/day2_screenshots/` — Tool checks (`git --version`, `whoami`, `hostname`), Python install with *Add to PATH*, post-install `python --version`, redacted `systeminfo`, and ticked `digital_safety_checklist.md`.
- [ ] `evidence/day3_screenshots/` — Day 3 files, student hardware/OS answers, and student `my_practice/` folder results.
- [ ] `evidence/day4_screenshots/` — `Cisco_Practice/` listing, student terminal runs for Exercises 1–10, and redacted `ipconfig` / `tasklist` outputs.
- [ ] `evidence/day5_screenshots/` — Final `cisco-ideathon-challenge-48/` structure, `project_log.md`, `README.md`, and `final_week1_report.md`.
- [ ] Optional: Confirm deletion of old top-level duplicate folders (`day1_baseline/`–`day4_command_line/`) only after verifying everything inside `cisco-ideathon-challenge-48/`.
