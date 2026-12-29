# Day 4 – Actual Verified Command Outputs

**Student Profile:** 2nd-Year BTech IT  
**Program:** Cisco Ideathon 2026 – Challenge 48, Domain 3: Emerging Technologies  
**Date Executed:** 2026-12-29  
**Shell Used:** Windows PowerShell 5.1

> **Privacy Note:** IP addresses and Product IDs are redacted below so this document can be safely shared in reports or GitHub repositories.  
> **Safety Note:** Destructive commands (`del`, `rmdir`) were **not** executed without your permission. They are explained in [command_reference.md](./command_reference.md) and left for safe preview using `-WhatIf`.

---

## 1. Phase 3 – `Cisco_Practice` Navigation & File Operations

### Create Folders & Verify with `pwd` and `dir`
```text
=== 1. pwd (after navigating to Cisco_Practice) ===
Path
----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice

=== 2. dir (after creating 4 subfolders) ===
Name      Mode
----      ----
Documents d-----
Evidence  d-----
Projects  d-----
Reports   d-----
```

### Create `welcome.txt` in `Documents`, Verify with `pwd`, `type`, and `dir`
```text
Path
----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Documents

Hello from Cisco Ideathon 2026 - Day 4!

Name        Length
----        ------
welcome.txt     41
```

### Copy `welcome.txt` to `Evidence\welcome_copy.txt` & Verify
```text
Name             Length
----             ------
welcome_copy.txt     41
```

### Create `draft_report.txt` in `Documents`, Move to `Reports\`, & Verify
```text
Documents folder now:
Name        Length
----        ------
welcome.txt     41

Reports folder now:
Name             Length
----             ------
draft_report.txt     48
```

### Final Recursive Listing (`dir -Recurse`)
```text
FullName                                                                        Mode
--------                                                                        ----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Documents                 d-----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Evidence                  d-----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Projects                  d-----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Reports                   d-----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Documents\welcome.txt     -a----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Evidence\welcome_copy.txt -a----
D:\AntiGravity\cisco\day4_command_line\Cisco_Practice\Reports\draft_report.txt  -a----
```

---

## 2. Phase 4 – System Information Commands

### `whoami`
```text
laptop-oovtgnrq\devakumar
```

### `hostname`
```text
LAPTOP-OOVTGNRQ
```

### `ipconfig` *(IP addresses redacted for privacy)*
```text
Unknown adapter McAfee VPN:
   Media State . . . . . . . . . . . : Media disconnected

Wireless LAN adapter Wi-Fi 2:
   Media State . . . . . . . . . . . : Media disconnected

Wireless LAN adapter Wi-Fi 4:
   Media State . . . . . . . . . . . : Media disconnected

Wireless LAN adapter Wi-Fi:
   IPv6 Address. . . . . . . . . . . : [REDACTED]
   Temporary IPv6 Address. . . . . . : [REDACTED]
   Link-local IPv6 Address . . . . . : [REDACTED]
   IPv4 Address. . . . . . . . . . . : [REDACTED]
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : [REDACTED]
```

### `systeminfo` *(Summary from verified Day 2 check; Product ID & IP redacted)*
```text
Host Name:                     LAPTOP-OOVTGNRQ
OS Name:                       Microsoft Windows 11 Home Single Language
OS Version:                    10.0.26300 N/A Build 26300
System Manufacturer:           HP
System Model:                  Victus by HP Gaming Laptop 15-fb3xxx
System Type:                   x64-based PC
Processor(s):                  AMD64 Family 25 Model 124 Stepping 0 AuthenticAMD ~2497 Mhz
Total Physical Memory:         15,599 MB
Available Physical Memory:     2,485 MB
Virtualization-based security: Running
Product ID / IP addresses:     [REDACTED for privacy]
```

### `tasklist` *(First 15 lines of 335 total lines returned)*
```text
Image Name                     PID Session Name        Session#    Mem Usage
========================= ======== ================ =========== ============
System Idle Process              0 Services                   0          8 K
System                           4 Services                   0        144 K
Secure System                  188 Services                   0     69,120 K
Registry                       232 Services                   0     54,360 K
smss.exe                       716 Services                   0      1,212 K
csrss.exe                     1244 Services                   0      5,736 K
wininit.exe                   1460 Services                   0      7,728 K
services.exe                  1600 Services                   0     10,396 K
LsaIso.exe                    1612 Services                   0      2,788 K
lsass.exe                     1620 Services                   0     35,548 K
svchost.exe                   1760 Services                   0     53,652 K
fontdrvhost.exe               1780 Services                   0      2,372 K
Total lines returned by tasklist: 335
```
