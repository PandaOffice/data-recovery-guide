# How to Recover Deleted Files on Mac

[← Back to Guides Index](../README.md)

Deleting files on macOS—whether via `Option + Command + Delete` (*Delete Immediately*), `Command + Shift + Delete` (*Empty Trash*), or terminal `rm`—behaves differently depending on whether the files lived on your internal `Macintosh HD` system volume, an iCloud-synced folder, or an external USB drive / SD card.

Modern Macs have strong built-in snapshot and cloud safety nets, **but** they also enforce strict volume encryption, System Integrity Protection (`SIP`), and SSD `TRIM` policies that tightly limit raw internal-disk sector carving. Checking the right built-in macOS recovery layers first—and understanding what software scans can and cannot access—saves critical time and prevents further data loss.

> [!IMPORTANT]
> **Stop Writing First:** If the deleted files were on an external drive, USB stick, or SD card, eject and unplug it immediately until your destination drive is ready. If the files were on your Mac's internal drive, quit heavy apps, pause downloads, and prepare an **external USB drive** to hold any tools or restored files.

---

## 1. Check Five Zero-Risk Built-In macOS Recovery Layers

Before running third-party software, inspect every native macOS retention location in this order:

### 1.1 Dock Trash (Including External Volume `.Trashes`)
- Click the **Trash** icon in the Dock and search by filename or sort by **Date Added**.
- **Crucial external-drive detail:** macOS stores deleted files from an external USB drive or SD card inside a hidden `.Trashes` folder *on that external drive itself*. Those files only appear in your Mac's Trash window **while that specific external drive is plugged in**.

### 1.2 App-Specific "Recently Deleted" Views (30-Day Window)
Several Apple apps maintain independent 30-day trash queues separate from Finder's Trash:
- **Apple Photos:** Open **Photos -> Utilities -> Recently Deleted** (unlock with Touch ID or password) to restore deleted photos and videos directly.
- **Notes & Voice Memos:** Check the **Recently Deleted** folder in each app's sidebar.

### 1.3 iCloud Drive Web Recovery (`icloud.com`)
If **Desktop & Documents Folders** sync is enabled under *System Settings -> Apple Account -> iCloud -> iCloud Drive*, deleting a file from your Mac Desktop also deletes it from iCloud Drive—moving it into iCloud's server-side recovery queue for **30 days**:
1. Sign in to `icloud.com` (from another device or lightweight browser tab).
2. Scroll to the bottom or open **iCloud Drive -> Recently Deleted** (as well as *Data Recovery -> Restore Files* under Account Settings).

### 1.4 Time Machine & Local APFS Snapshots (`tmutil`)
Even if your external Time Machine drive was **not** plugged in today, macOS automatically records hourly **local snapshots** on internal APFS volumes whenever Time Machine is configured:
1. Open the Finder folder where the missing file used to live.
2. Open **Time Machine** from the menu bar (*Browse Time Machine Backups*). Use the timeline arrows on the right edge to step back an hour or a day and click **Restore**.
3. You can also verify whether local snapshots exist without modifying anything by running this read-only command in **Terminal**:
   ```zsh
   tmutil listlocalsnapshots /
   ```

---

## 2. Understand macOS Storage, Encryption & SSD Boundaries

Before running a disk scan on macOS, verify how your target drive is configured:

| Storage Scenario | Key macOS Behavior | Practical Recovery Guidance |
| :--- | :--- | :--- |
| **External HDD, USB Drive, or SD Card** | Removable drives typically do not run automatic background `TRIM`, leaving deleted file blocks intact until overwritten. | **Highest DIY recovery potential** — keep unplugged until scanning, and save recovered files to a *different* drive. |
| **Internal Mac SSD** | macOS issues `TRIM` commands on internal flash storage and protects system volumes via hardware-backed Secure Enclave encryption and `FileVault`. | Check Time Machine snapshots & iCloud first; minimize Mac usage immediately. Once internal SSD blocks are cleared by `TRIM`, raw bytes cannot be reconstructed. |
| **Locked `FileVault` / Encrypted External Volume** | Sectors are encrypted with XTS-AES-128/256 hardware or volume keys. | You **must** unlock the volume with its password or recovery key so macOS can read decrypted logical blocks; locked encrypted containers cannot be signature-carved. |

---

## 3. When to Stop DIY Recovery on a Mac

> [!CAUTION]
> **Disconnect Immediately If Hardware Symptoms Appear:**
> Do **not** run Disk Utility *First Aid* or software recovery scans if:
> - An external mechanical drive clicks, hums loudly, or repeatedly mounts and unmounts on your Desktop.
> - **Disk Utility** (*View -> Show All Devices*) hangs indefinitely or reports a 2 TB drive as `0 KB` / `Media` with SMART or I/O errors.
> - An SD card or USB drive feels unusually hot within seconds of insertion.
>
> Repeated read retries on failing platters or degraded flash chips cause permanent sector loss. Eject/unplug the device and consult a professional hardware recovery specialist.

---

## 4. Scanning & Previewing Files with Drecov for macOS

Following the official [Complete Instructions for PandaOffice Drecov on Mac](https://drecov.pandaoffice.com/complete-instructions-for-pandaoffice-drecov-mac/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=mac), [**Drecov Data Recovery for Mac**](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=mac) (`v1.0.0.1`, for **macOS 11.0 or later**) provides a guided workflow across internal Mac locations and removable media:

1. **Install & grant macOS Full Disk Access when required:** Mount `Drecov_for_Mac.official.dmg` and run `Drecov Installer` (avoid downloading large files onto `Macintosh HD` right after internal data loss whenever possible). To scan protected locations on `Macintosh HD`, open **Apple menu -> System Settings -> Privacy & Security -> Full Disk Access**, enable **Drecov** using your Mac administrator credentials, and click **Quit & Reopen**. If scanning a password-protected volume, enter its password when prompted—Drecov does not bypass volume encryption.
2. **Select the target volume or Quick Access location:** Under **Hard Drives and Locations** (or **SD Card Recovery**), select `Macintosh HD – Data`, an external drive/USB/SD card, or a **Quick Access** shortcut (`Desktop`, `Trash`, `Documents`, or `Select Folder`).

![macOS Step 1 — Select storage location](../assets/mac-1-select.png)

3. **Click `"Go to Recover"` and filter results:** When the `"Scan Completed!"` summary dialog appears, click **`"Go to Recover"`** (or run **Deep Scan Recovery** from the left sidebar for a deeper sector-by-sector search). Browse **File Location** (`Trash`, `Users`, `Applications`, `Reconstructed`) or **File Type** (`Pictures`, `Videos`, `Document`, `Audio`, `Archives`, `UnSaved Files`), and narrow lists with **Filter** (`File Status`, `File Type`, `Date Modified`, `File Size`) and **Search**.

![macOS Step 3 — Browse and filter macOS scan results](../assets/mac-3-results.png)

4. **Preview supported files when available:** Double-click Office documents, PDFs, presentation decks, images, videos, or ZIP archives to verify contents before restoring. Remember that the bottom `Files Found` counter indicates discovered entries rather than guaranteeing every item survived untouched.

![macOS Step 4 — Preview supported files on macOS](../assets/mac-4-preview.png)

5. **Save recovered files to a separate external drive:** While the free trial includes scanning, searching, filtering, and available file previews, saving recovered files requires a valid recovery license or available recovery credits. Click **`"Recover"`**, and in `"Select the path to save the data"` pick a **separate external USB/SSD/HDD drive** (marked with a green shield icon—never write directly back onto the source volume), keeping **Eliminate damaged files** and **Restore file path** checked as desired.

![macOS Step 5 — Save recovered files to a different drive](../assets/mac-5-save.png)

---

## 5. Verify Restored Files Before Reusing Media

1. **Test files with Quick Look & native apps:** Press `Spacebar` (Quick Look) and open critical files directly in Preview, Pages/Word, Numbers/Excel, or QuickTime Player to confirm complete content from start to end.
2. **Compare file sizes and metadata:** Zero-byte files or truncated documents indicate sectors that were already overwritten prior to scanning.
3. **Keep a dual backup:** Copy verified files to both your Mac and an independent backup (Time Machine or cloud storage) before reformatting or reusing an affected USB drive or SD card.

---

## Authoritative References

- Apple Support — [If You Can't Find a File on Mac](https://support.apple.com/en-us/105038)
- Apple Support — [Restore Items Backed Up with Time Machine on Mac](https://support.apple.com/guide/mac-help/restore-files-mh11422/mac)
- Apple Support — [File System Formats Available in Disk Utility](https://support.apple.com/guide/disk-utility/file-system-formats-dsku19ed921c/mac)
- Apple Support — [Protect Data on Your Mac with FileVault](https://support.apple.com/guide/mac-help/protect-data-on-your-mac-with-filevault-mh11785/mac)
- PandaOffice Official Manual — [Complete Instructions for PandaOffice Drecov (Mac)](https://drecov.pandaoffice.com/complete-instructions-for-pandaoffice-drecov-mac/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=mac)
- PandaOffice Official Tutorials — [Drecov Data Recovery Tutorials for Mac](https://drecov.pandaoffice.com/pandaoffice-drecov-data-recovery-tutorials-mac/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=mac)
