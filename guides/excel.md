# How to Recover Deleted Excel Files

[← Back to Guides Index](../README.md)

Losing an important Microsoft Excel workbook (`.xlsx`, `.xlsm`, `.xlsb`, or `.xls`)—whether through `Shift + Delete`, an emptied Recycle Bin / Trash, an accidental overwrite, or an application crash before saving—puts hours of formulas, financial schedules, and data tables at risk.

Fortunately, Microsoft Excel and cloud sync platforms create **more hidden backup and temporary artifacts** than almost any other desktop application. Knowing where those built-in recovery copies live—and knowing how to tell a real `.xlsx` workbook apart from a `165-byte` temporary lock file during disk recovery—dramatically improves your odds of getting an accurate spreadsheet back.

> [!IMPORTANT]
> **Stop Saving to the Same Drive First:** If the deleted Excel file was on your local `C:` drive or an external USB stick, stop writing new files to that volume immediately and prepare a **separate drive** (such as a clean USB flash drive or secondary partition) to hold any tools and exported files.

---

## 1. Understand Excel File Formats (Don't Mistake `~$` Lock Files for Data!)

When searching folders or reviewing data-recovery scan results, you will encounter several Excel-related extensions that behave very differently:

| File Pattern | Typical Size | Technical Structure | What It Actually Contains |
| :--- | :--- | :--- | :--- |
| **`Report.xlsx`** | `10 KB – 100 MB+` | OpenXML `ZIP` container (`50 4B 03 04`) holding `xl/workbook.xml` & `xl/worksheets/*.xml`. | **Full modern Excel workbook** (sheets, values, formulas, formatting; no VBA macros). |
| **`Model.xlsm` / `.xlsb`** | `15 KB – 200 MB+` | OpenXML `ZIP` with `vbaProject.bin` (`.xlsm`) or binary records inside `ZIP` (`.xlsb`). | **Full macro-enabled or binary Excel workbook.** |
| **`Legacy.xls`** | `20 KB – 50 MB+` | Compound File Binary (`D0 CF 11 E0`, Excel 97–2003 BIFF8). | **Full legacy Excel workbook.** |
| **`~$Report.xlsx`** | **`~165 Bytes`** | Tiny owner-lock stub created while a workbook is open. | **Contains ONLY your username**—zero spreadsheet cells! Never rely on `~$` stubs as your recovered data. |
| **`A1B2C300` (`.tmp`) / `.asd` / `.xlk`** | Same size as your real workbook | Temporary atomic-save or AutoRecover files written by Excel in the same folder or AutoRecover cache. | **Often holds a complete, intact copy of your workbook** from minutes before deletion or crash! |

> **Why `.tmp` files matter in Excel:** Whenever you press `Ctrl + S` in Excel, Excel does *not* overwrite `Report.xlsx` directly in place. Instead, it writes your updated workbook to a randomly named temporary file (such as `84F2A100`) in the same folder, deletes the old `Report.xlsx`, and renames the temporary file to `Report.xlsx`. That atomic save pattern frequently leaves recoverable prior generations in unallocated disk blocks!

---

## 2. Check Four Zero-Risk Excel & OS Backup Locations First

Before running a disk scanner, inspect these built-in Microsoft Office and OS recovery locations:

### 2.1 OneDrive / SharePoint Recycle Bin & Version History
If your workbook lived inside a synced `Desktop`, `Documents`, or corporate OneDrive/SharePoint folder:
1. Log into `onedrive.live.com` (or your organization's SharePoint web portal) from another device or browser tab.
2. Check **Recycle bin** on the left sidebar for deleted `.xlsx` files (retained for 30–93 days depending on account type).
3. If the file still exists but critical tabs were deleted and saved over, right-click the file -> **Version history** to download an earlier timestamped snapshot.

### 2.2 Excel's Built-In "Recover Unsaved Workbooks" Cache
If a workbook was closed without saving or lost during a crash:
1. On **Windows**, open Excel and go to **File -> Info -> Manage Workbook -> Recover Unsaved Workbooks** (or inspect `%LocalAppData%\Microsoft\Office\UnsavedFiles` and `%AppData%\Microsoft\Excel\` directly in File Explorer).
2. On **macOS**, inspect `~/Library/Containers/com.microsoft.Excel/Data/Library/Preferences/AutoRecovery` in Finder (*Go -> Go to Folder*).
3. If you find an `.xlsb` or `.asd` AutoRecover file matching your edit timestamp, **immediately copy it to a separate drive** before opening it.

### 2.3 Windows "Previous Versions" or macOS Time Machine
- **Windows:** Right-click the parent folder that held the spreadsheet -> **Properties -> Previous Versions** to check File History or VSS shadow copies.
- **macOS:** Open the parent folder in Finder and launch **Time Machine** from the menu bar to check hourly local APFS snapshots.

### 2.4 Email Attachments & Collaboration Chat Logs
Check *Sent Items* in Outlook/Gmail and file-transfer histories in Teams, Slack, or DingTalk/WeChat—recovering a clean copy emailed yesterday morning takes 10 seconds and gives you a verified baseline even if you still scan for today's edits.

---

## 3. When to Stop DIY Recovery

> [!CAUTION]
> **Hardware Failure Check:**
> Do **not** run disk scans if the hard drive, SSD, or USB thumb drive clicks, grinds, overheats, disconnects repeatedly, or shows `0 B` physical capacity in Disk Management / Disk Utility. Unplug failing hardware immediately and consult a professional data-recovery lab for critical accounting or business records.

---

## 4. Scanning & Previewing Deleted Excel Workbooks with Drecov

Following the official [PandaOffice Drecov Excel Recovery guide](https://drecov.pandaoffice.com/excel-recovery.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=excel), when built-in backups do not hold your latest spreadsheet and your storage media is healthy, you can scan for lost `.xlsx` and `.xls` workbooks using [**PandaOffice Drecov**](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=excel) on **Windows** (`v2.1.5.0`) or **macOS 11.0 or later** (`v1.0.0.1`):

1. **Install on a separate drive:** Never download or install recovery software onto the same partition where the Excel file was lost.
2. **Select the target partition or Quick Access location:** Launch Drecov, pick the drive, USB stick, or **Quick Access** location (`Desktop`, `Recycle Bin` / `Trash`, `Documents`, or `Select Folder`), click **`"Go to Recover"`** after `"Scan Completed!"`, and run **Deep Scan Recovery** from the left sidebar if older or formatted workbooks do not appear in the initial pass.
3. **Inspect `Document`, `UnSaved Files`, and `Archives`:**
   - Open **File Type -> Document** and filter by **`.xls` or `.xlsx`** (and also inspect the dedicated **`UnSaved Files`** folder in the left tree, as well as **`Archives` -> `.zip`** after a quick-format deep scan, since `.xlsx` OpenXML workbooks use a `50 4B 03 04` `ZIP` container structure).
   - Use **Filter** (`File Size`, `Date Modified`) to skip `165-byte` `~$` lock stubs and pinpoint candidates matching your real workbook's size (`15 KB+`) and timestamp.
4. **Preview worksheets and save to a separate green-shield drive:** During the free trial, double-click `.xls` / `.xlsx` candidates to preview supported workbook content and verify worksheet accuracy when available. (Drecov also provides a **Document Repair** tool under *Corrupted File Repair* in the left sidebar.) Saving recovered or repaired workbooks requires a valid license or corresponding entitlements/credits—always select a **separate physical drive** (marked with the green shield icon) in `"Select the path to save the data"`.

---

## 5. Safely Repairing & Auditing Restored Spreadsheets

Once exported onto your separate destination drive, **never trust financial or operational numbers until you audit the workbook structure**:

1. **Use Excel's *Open and Repair* strictly on a duplicate copy:**
   - Make a duplicate copy of the recovered `.xlsx` file first.
   - In Excel, go to **File -> Open -> Browse**, single-click the duplicate copy, click the small dropdown arrow next to the **Open** button, and choose **Open and Repair...** (try **Repair** first; use **Extract Data** only if *Repair* fails, as *Extract Data* can strip formulas down to static values).
2. **Audit every worksheet before putting the file back into production:**
   - Verify that all worksheet tabs (including hidden tabs) are present;
   - Search across the entire workbook (`Ctrl + F` -> *Look in: Values*) for unexpected `#REF!`, `#NAME?`, `#VALUE!`, or `#N/A` errors caused by missing linked ranges;
   - Reconcile key summary totals against known control figures, then save the verified workbook under a clean new versioned filename backed up in two places.

---

## Authoritative References

- Microsoft Support — [Recover an Earlier Version of an Office File](https://support.microsoft.com/en-us/office/collab-files/recover-an-earlier-version-of-an-office-file)
- Microsoft Support — [Repair a Corrupted Workbook in Microsoft Excel](https://support.microsoft.com/en-us/excel/repair-a-corrupted-workbook)
- Microsoft Support — [Windows File Recovery (`winfr`) Official Guide](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)
- PandaOffice Official Guide — [Excel File Recovery Software & Tutorials (`XLS` / `XLSX`)](https://drecov.pandaoffice.com/excel-recovery.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=excel)
