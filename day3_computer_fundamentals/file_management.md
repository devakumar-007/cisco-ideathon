# Day 3 – File Management Practice (Simple Guide)

**Student Profile:** 2nd-Year BTech IT  
**Program:** Cisco Ideathon 2026 – Challenge 48, Domain 3: Emerging Technologies  

---

## 1. Basic File Operations (Windows PowerShell Commands)

Always practice **safe file operations**—double-check paths before deleting anything, and prefer working inside a practice folder!

| Operation | What It Does | Safe PowerShell Example |
| :--- | :--- | :--- |
| **Create folder** | Makes a new folder | `New-Item -ItemType Directory -Path ".\my_folder"` |
| **Create file** | Makes a new empty/text file | `New-Item -ItemType File -Path ".\my_folder\notes.txt"` |
| **Copy file** | Duplicates a file (original stays!) | `Copy-Item ".\notes.txt" ".\backup\notes_copy.txt"` |
| **Rename file** | Changes a file's name | `Rename-Item ".\notes_copy.txt" "day3_notes.txt"` |
| **Move file** | Transfers a file to a new folder | `Move-Item ".\day3_notes.txt" ".\archive\"` |
| **Delete file** | Removes a file (careful—check first!) | `Remove-Item ".\temp_test.txt"` *(add `-WhatIf` to preview safely!)* |

> **Golden Safety Tip:** Adding **`-WhatIf`** to `Remove-Item`, `Move-Item`, or `Copy-Item` in PowerShell shows what *would* happen **without actually changing anything**!

---

## 2. Understanding File Extensions

The letters after the last dot (`.`) tell Windows which kind of file it is and what app should open it.

| Extension | Type of File | Usually Opens With |
| :--- | :--- | :--- |
| `.txt` | Plain text note | Notepad / IDE |
| `.md` | Markdown formatted document | IDE / Markdown viewer |
| `.py` | Python source code | Python / IDE |
| `.html` | Web page | Browser / IDE |
| `.pdf` | Fixed-layout document | Browser / PDF reader |
| `.png` / `.jpg` | Image / screenshot | Photos app |
| `.zip` | Compressed archive (multiple files packed together) | File Explorer |
| `.exe` | Windows installer / runnable program | **Be careful — only run trusted files!** |

---

## 3. How to Organize a Project Folder

A clean structure saves hours during hackathons like **Cisco Ideathon**:

```text
day3_computer_fundamentals/
└── sample_project/
    ├── docs/
    │   ├── project_idea.md
    │   └── renamed_notes.txt
    ├── src/
    │   └── hello.txt
    ├── assets/
    └── backup/
        └── project_idea_backup.md
```

**Good naming rules:**
- Use lowercase letters and underscores (like `day3_notes.md`), not messy spaces or `final_FINAL_v2_new.docx`.
- Put code in `src/`, documents in `docs/`, images/screenshots in `assets/`, and copies in `backup/`.

---

## 4. Instructor's Safe Demonstration Log
*(Note: This demo was executed by the assistant inside `day3_computer_fundamentals\sample_project\` to show you how the commands work safely. It does **not** count as your completed student exercise.)*

**Exact demo sequence performed:**
1. Created `sample_project/` with subfolders `docs/`, `src/`, `assets/`, `backup/`.
2. Created `docs/project_idea.md` and `src/hello.txt`.
3. **Copied** `docs/project_idea.md` → `backup/project_idea_backup.md` (original kept safe).
4. Created `draft.txt` at root, **renamed** it to `renamed_notes.txt`, and **moved** it into `docs/`.
5. Created a temporary file `temp_delete_me.txt`, previewed deletion with `-WhatIf`, then **safely deleted** only that temp file.

---

## 5. Phase 5 – Five File-Management Exercises (Student Attempt)

Do these **yourself** inside a new practice folder called `day3_computer_fundamentals\my_practice\` (never delete your real report files!):

1. **Exercise 1 (Create):** Create a folder called `my_practice` with two subfolders: `notes` and `backups`.
2. **Exercise 2 (Create file):** Inside `notes`, create a file named `draft1.txt` and write one sentence about what you learned today.
3. **Exercise 3 (Copy):** Copy `notes\draft1.txt` into `backups\draft1_copy.txt`.
4. **Exercise 4 (Rename & Move):** Rename `notes\draft1.txt` to `hardware_summary.txt`, then create a subfolder `completed` inside `my_practice` and move `hardware_summary.txt` into `completed\`.
5. **Exercise 5 (Safe Delete + Check):** Create `temp.txt` inside `my_practice`, run `Remove-Item .\temp.txt -WhatIf` first to preview safely, then delete `temp.txt`. Check what files remain in `my_practice` (and take a screenshot for evidence!).

- **Student Completion Status:** *Pending — will be updated only after you actually perform them.*
