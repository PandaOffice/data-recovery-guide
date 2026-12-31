# How to Recover Permanently Deleted Files on Windows

[← Back to Guides Index](../README.md)

Files on Windows bypass the Recycle Bin more easily than most users expect: pressing `Shift + Delete`, deleting a folder larger than the Recycle Bin's configured size quota, deleting files from a removable USB drive or SD card, or running a command-line script (`del` / `Remove-Item`) removes the file without placing a copy on the Desktop Recycle Bin.

Even then, "permanently deleted" in File Explorer only means Windows removed the file's directory reference and marked its storage clusters available. If those clusters have not yet been overwritten—or if Windows or a cloud service kept a shadow copy—you still have a realistic path to recovery.

> [!IMPORTANT]
> **Before You Download Anything on Windows:** If the missing files were on your `C:` system partition (such as `Desktop`, `Documents`, or `Downloads`), stop downloading large apps, close heavy browser tabs, and prepare a **separate USB flash drive or secondary hard drive** (`D:`, `E:`) to hold tools and recovered files.

---

## 1. Check Four Built-In Windows & Cloud Sources First

Start with zero-cost, zero-risk copies built into Windows before running any disk scanner:

### Step 1.1: Double-Check Recycle Bin & Search All Local Drives
Sometimes files are accidentally dragged into an adjacent subfolder rather than deleted.
1. Open **Recycle Bin**, click the **View** tab -> **Details**, and sort by **Date Deleted**.
2. Open File Explorer (`Win + E`), select **This PC**, and search for a distinctive part of the filename or extension (for example, `ext:.xlsx datemodified:this week`) to rule out an accidental drag-and-drop move.

### Step 1.2: Check OneDrive (or Cloud Folder) Web Recycle Bin
On modern Windows installations, `Desktop`, `Documents`, and `Pictures` are frequently redirected inside `C:\Users\<Name>\OneDrive\`.
- When you `Shift + Delete` a synced OneDrive file locally, it skips the local Windows Recycle Bin—**but OneDrive's cloud Recycle Bin usually retains it for up to 30 days**.
- Sign in to `onedrive.live.com` (ideally from a phone or another PC to avoid local disk writes) and check **Recycle bin** in the left navigation pane.

### Step 1.3: Check File History & Folder "Previous Versions"
If Windows **File History** or a **System Protection** restore point recorded shadow copies of the volume:
1. Navigate to the **parent folder** that used to contain the deleted file (not the root drive).
2. Right-click the folder and select **Properties** (on Windows 11, click *Show more options* -> *Properties* or *Restore previous versions*).
3. Open the **Previous Versions** tab. If dated folder snapshots appear, click **Open** (or **Open in File History**) to inspect the snapshot and copy the needed files to a separate folder—avoid clicking *Restore* blindly if doing so would overwrite newer files in that directory.

### Step 1.4: Check Windows Backup (`Backup and Restore`)
Open **Control Panel -> System and Security -> Backup and Restore (Windows 7)**. If an external backup schedule was active, click **Restore my files** and search for the deleted path.

---

## 2. Decide Whether Disk Scanning Is Safe and Appropriate

If no backup copy exists, evaluate the drive's physical and storage characteristics before scanning:

- **Mechanical Hard Drive (`HDD`) vs. Internal `SSD`:** Deleted files on internal or external mechanical hard drives remain recoverable until new writes reuse those clusters. On an internal Windows `SSD` where `TRIM` is active, blocks deallocated by `TRIM` may return zeros shortly after deletion—making speed critical (see [How SSD TRIM Affects Data Recovery](ssd-trim.md)).
- **Hardware Health Check:** Open **Disk Management** (`Win + X` -> *Disk Management*). Verify that the drive appears Online with its expected total capacity.

> [!CAUTION]
> **When to Stop DIY Recovery on Windows:**
> Disconnect the drive and stop immediately if the disk makes clicking or grinding sounds, causes File Explorer to hang with `"Not Responding"` until unplugged, or shows `0 B` / repeated I/O device errors in Windows Event Viewer. Software scans cannot overcome failing drive heads or dead flash controllers.

---

## 3. Native CLI Option vs. Guided Graphical Workflow

### Option A: Microsoft's Command-Line `Windows File Recovery` (`winfr`)
Microsoft publishes an official command-line tool (`winfr`) via the Microsoft Store for technical users comfortable with terminal flags:
- Requires two distinct drive letters (for example, `winfr D: E:\RecoveryOutput /regular` or `/extensive`).
- **Limitation:** `winfr` offers no interactive folder browser or visual file preview prior to writing recovered candidates to the destination disk, and installing it from the Microsoft Store writes packages onto `C:`. Review Microsoft's [Windows File Recovery guide](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery) carefully for exact syntax before running it.

### Option B: Graphical Scan, Filter & Preview with Drecov for Windows
Following the official [PandaOffice Drecov Windows tutorial](https://drecov.pandaoffice.com/how-to-use-pandaoffice-drecov-recover.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=windows), you can visually browse folder structures, filter large scan lists, and preview supported files before saving them using [**Drecov Data Recovery for Windows**](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=windows) (`v2.1.5.0`):

1. **Install onto a separate drive:** Download and install Drecov onto a partition **different** from the one where files were lost (for example, install on `C:` when recovering `D:`, or use a separate external drive if `C:` suffered data loss).
2. **Select the target drive or mode:** Launch Drecov. Under **Hard Drive Recovery** (or **SD Card Recovery** / **Lost Partition Recovery** in the left sidebar), select the affected disk partition (`Local Disk`), external hard drive, USB flash drive, or targeted location (`Desktop`, `Recycle Bin`, or `Select Folder`) and click **Scan**.

![Windows Step 1 — Select storage location](../assets/win-1-select.png)

3. **Review `"Scan Completed!"` and filter by path or format:** When the summary pop-up displays the total found files and combined size, click **`"Go to Recover"`** (or choose **Deep Scan Recovery** if older deleted files are missing). Switch between **File Location** (original folder paths, `Recycle Bin`, `UnSaved Files`, `File Path Lost`) and **File Type** (`Pictures`, `Videos`, `Document`, `Audio`, `Archives`), and use the top-right **Filter** (`File Status`, `File Type`, `Date Modified`, `File Size`) and **Search** bar to narrow candidates.

![Windows Step 3 — Browse and filter scan results](../assets/win-3-results.png)

4. **Preview supported files when available:** Double-click Word, Excel, PDF, PowerPoint, image, video, or archive candidates to inspect content integrity (with zoom and rotation controls on images) inside the preview window during the free trial.

![Windows Step 4 — Preview supported files](../assets/win-4-preview.png)

5. **Save recovered files to a separate green-shield drive:** Saving recovered files requires a valid recovery license or available recovery credits. Check your desired files, click **`"Recover"`**, and in `"Select the path to save the data"` choose a **separate physical drive** (marked with a green shield icon—never the source partition), keeping **Eliminate damaged files** and **Restore file path** enabled as needed.

![Windows Step 5 — Save to a separate drive](../assets/win-5-save.png)

---

## 4. Post-Recovery Verification Checklist

Never delete your recovery workspace or reuse the source disk until you complete three checks on the exported files:

1. **Open representative files natively:** Open restored `.docx`, `.xlsx`, `.pdf`, `.jpg`, or `.mp4` files in their standard applications—do not rely solely on File Explorer icons or file sizes.
2. **Check multi-page documents and media timelines:** Scroll to the last page of PDFs/documents and scrub to the end of video/audio clips to verify no truncated blocks occurred near the end of the file.
3. **Create a second backup copy:** Once verified, back up your restored files to a second drive or cloud account before returning the original disk to normal service.

---

## Authoritative References

- Microsoft Support — [Windows File Recovery (`winfr`) Official Guide](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)
- Microsoft Learn — [Master File Table & File Systems Overview](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table)
- Microsoft Support — [Recover an Earlier Version of an Office File](https://support.microsoft.com/en-us/office/collab-files/recover-an-earlier-version-of-an-office-file)
- PandaOffice Official Tutorial — [How to Use PandaOffice Drecov on Windows](https://drecov.pandaoffice.com/how-to-use-pandaoffice-drecov-recover.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=windows)
