# Day 4 Report – Command-Line Basics & File Navigation

**Student Profile:** 2nd-Year BTech IT  
**Competition:** Cisco Ideathon 2026 – Challenge 48  
**Domain:** Domain 3 – Emerging Technologies  
**Date:** 2026-12-29  
**Overall Status:** Reference Guide & Demo Complete — 10 Student Exercises Pending

> **Honesty & Safety Note:** No destructive commands (`del`, `rmdir`) were executed without your permission. Your 10 independent exercises are marked **Pending** until you actually try them.

---

## 1. Commands Learned
See full CMD vs PowerShell comparison table in [command_reference.md](./command_reference.md):
- **File & Folder Navigation (10):** `pwd`, `dir`, `cd`, `mkdir`, `rmdir`, `copy`, `move`, `del`, `type`, `cls`
- **System Information (5):** `whoami`, `hostname`, `ipconfig`, `systeminfo`, `tasklist`

---

## 2. Phase 3 – `Cisco_Practice` Demonstration Status

| Operation | Status | Verified Result |
| :--- | :---: | :--- |
| Create `Cisco_Practice` with `Documents`, `Projects`, `Reports`, `Evidence` | Done (Mentor Demo) | All 4 subfolders confirmed via `dir` |
| Navigate into `Documents` & create `welcome.txt` | Done (Mentor Demo) | Verified via `pwd`, `type`, and `dir` (`41` bytes) |
| Copy `welcome.txt` → `Evidence\welcome_copy.txt` | Done (Mentor Demo) | Verified in `Evidence\` (`41` bytes) |
| Create `draft_report.txt` in `Documents` & move → `Reports\` | Done (Mentor Demo) | Removed from `Documents\`, verified in `Reports\` (`48` bytes) |
| Destructive commands (`del`, `rmdir`) | Skipped by Safety Rule | Not executed without student permission |

---

## 3. Practical Exercises (Phase 5)
- **Exercises Prepared:** 10 independent tasks in [practical_exercises.md](./practical_exercises.md)
- **Completed by Student:** `0 / 10` (*Pending*)

---

## 4. Actual Command Outputs
All verified command outputs (with IP addresses and Product ID redacted for privacy) are recorded in [command_outputs.md](./command_outputs.md).

---

## 5. Errors and Fixes

| Issue | What Happened | Fix |
| :--- | :--- | :--- |
| `tasklist` hung in restricted mode | The initial combined command timed out waiting for `tasklist` because restricted mode blocks process/WMI queries. | Cancelled the stuck task and re-ran `tasklist` with full read-only access; captured real output (`335` total lines). |
| Student exercise errors | *Pending* | *Will be recorded when you share your attempts for Exercises 1–10.* |

---

## 6. Related Files
- [command_reference.md](./command_reference.md)
- [practical_exercises.md](./practical_exercises.md)
- [command_outputs.md](./command_outputs.md)
- [day4_report.md](./day4_report.md) *(this report)*

---

## 7. Evidence & Screenshot Checklist
- [ ] Screenshot of `day4_command_line/` showing all 4 markdown files and `Cisco_Practice/`.
- [ ] Screenshot of `Cisco_Practice/` recursive listing showing `Documents\welcome.txt`, `Evidence\welcome_copy.txt`, and `Reports\draft_report.txt`.
- [ ] Screenshot of your own terminal running `whoami`, `hostname`, and `tasklist` (blur IP addresses if showing `ipconfig`!).
- [ ] Screenshot(s) showing **your own independent attempts** for Exercises 1–10 in `practical_exercises.md`.
- [ ] Screenshot of `day4_report.md` after your exercises are reviewed and recorded.
