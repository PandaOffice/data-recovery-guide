# NTFS vs. FAT32 vs. exFAT: How File Systems Affect Data Recovery

[← Back to Guides Index](../README.md)

Two identical `1 TB` external drives suffering the exact same accidental deletion can produce noticeably different recovery results—one returning intact folder trees and filenames in two minutes, the other returning generic numbered files without folder names after an hour-long scan. Often, the difference comes down to **how the partition's file system organized metadata before the loss**.

This engineering reference compares the three most common cross-platform file systems documented by Microsoft and supported across removable media—**`NTFS`**, **`FAT32`**, and **`exFAT`**—explaining how each tracks file locations, what each alters when a file is deleted, and how to handle volumes safely without damaging surviving metadata.

> [!NOTE]
> **Educational Architecture Scope:** This article describes standard **operating-system file-system specifications** published by Microsoft and Apple. Actual recovery and preview availability in any desktop recovery application depends on your operating system, storage device, file format, and media condition.

---

## 1. Architectural Comparison at a Glance

| File System Feature | `NTFS` *(Windows Default)* | `FAT32` *(Legacy Removable Media)* | `exFAT` *(Modern SDXC & Cross-Platform USB)* |
| :--- | :--- | :--- | :--- |
| **Typical Devices** | Windows internal drives (`C:`, `D:`) & Windows-only external HDDs/SSDs. | Smaller USB sticks (`<= 32 GB` in Windows UI), dashcams, legacy hardware, `EFI` boot partitions. | `64 GB+` SDXC camera cards, modern cross-platform external SSDs/HDDs shared between Windows & Mac. |
| **Max Single File Size** | Virtually unlimited for consumer workloads (`16 TB+`). | **`4 GB - 1 byte`** (`4,294,967,295` bytes). | Virtually unlimited (`16 EB` theoretical). |
| **Metadata Catalog Structure** | Centralized **Master File Table (`$MFT`)** with `1 KB` structured attribute records + `$Bitmap` & transaction journal (`$LogFile`). | Hierarchical directory tables + dual **File Allocation Tables (`FAT1` / `FAT2`)** linking cluster chains. | Allocation Bitmap + Directory Entry sets (`File`, `Stream Extension`, `File Name` records) + optional `FAT` chain. |
| **What Changes on Delete** | `$MFT` record header flag cleared (`in-use` bit unset) and `$Bitmap` clusters marked free; **data runs inside the `$MFT` record often remain intact** until the slot is reused. | First byte of directory entry overwritten with `0xE5`, **and cluster chain entries in the `FAT` table are zeroed**. | Directory entry type bit (`0x80` in-use flag) cleared to mark inactive (`0x05`, `0x40`, `0x41`), and Allocation Bitmap bits cleared. |
| **Metadata Journaling** | Yes (`$LogFile` metadata transaction journal prevents structural corruption on power loss). | No metadata journal (sudden unplugging easily corrupts FAT tables). | No metadata journal (more vulnerable to sudden cable removal during writes). |

---

## 2. How Each File System Impacts Recovery Scenarios

### 2.1 `NTFS`: Rich `$MFT` Metadata Records
In `NTFS`, every file and folder is described by at least one `1,024-byte` record inside the **Master File Table (`$MFT`)**:

- **Tiny "Resident" Files:** Files smaller than roughly `600–700 bytes` often live *entirely inside the `$MFT` record itself* (`$DATA` resident attribute) without occupying external clusters.
- **Larger "Non-Resident" Files:** The `$MFT` record stores compact **data runs** (starting cluster + cluster count for every fragment of the file), along with full Unicode filenames, parent directory IDs, and timestamps.
- **Recovery Consequence:** When a file is deleted on an `NTFS` mechanical drive, its `$MFT` record usually retains the exact data-run list—even for fragmented files—until a newly created file claims that specific `$MFT` slot. That is why stopping new file creation immediately on Windows drives preserves full folder paths so effectively. (On internal `NTFS` SSDs, however, `TRIM` can still zero the non-resident clusters even while the `$MFT` record remains visible; see [How SSD TRIM Affects Data Recovery](ssd-trim.md).)

### 2.2 `FAT32`: Cleared Cluster Chains & Fragmentation Risk
`FAT32` was designed in the 1990s for simplicity and broad device compatibility:

- Directory entries store only a file's **starting cluster number** and total byte size. To find the second, third, and thousandth cluster of a large file, the operating system walks a linked list inside the **File Allocation Table (`FAT`)**.
- **Recovery Consequence:** When a file is deleted in `FAT32`, the OS marks the directory entry's first character as `0xE5` **and zeroes out the linked list in the `FAT` table**.
  - If the file was written **contiguously** (one unbroken run of clusters from start to finish, common on freshly emptied memory cards), a scanner can still read from the starting cluster for the exact file size—or carve it cleanly by file header.
  - If the drive was heavily fragmented from months of partial deletions and rewrites, losing the `FAT` linked list makes reassembling multi-piece files (such as fragmented video clips) much harder.

### 2.3 `exFAT`: Built for Large Flash Media (`NoFatChain` Advantage)
Microsoft created `exFAT` specifically for high-capacity flash media (`SDXC` cards and large USB drives) without `FAT32`'s `4 GB` file ceiling:

- **The `NoFatChain` Optimization:** Unlike `FAT32`, `exFAT`'s Stream Extension directory entry includes a `GeneralSecondaryFlags` bit (`NoFatChain`). When a camera or computer writes a large `8 GB` video contiguously onto free space, `exFAT` sets `NoFatChain = 1`, stores the starting cluster and data length directly in the directory entry, and **bypasses the `FAT` linked list altogether**.
- **Caveat — No Metadata Journal:** Because neither `exFAT` nor `FAT32` maintains a metadata journal like `NTFS`, yanking an `exFAT` portable drive or SD card out of a Mac or PC without clicking **Eject / Safely Remove** while writes are cached in RAM frequently leaves the Allocation Bitmap invalid—triggering OS *"Unreadable / Needs Repair"* warnings on the next plug-in.

---

## 3. Critical Do's & Don'ts Across All File Systems

1. **Do NOT run `chkdsk /f` or Disk Utility *First Aid* before recovering missing files.**
   - `chkdsk /f` is designed to make a mounted file system consistent for future writes—not to save deleted user files. On corrupted `FAT32` / `exFAT` drives, `chkdsk /f` frequently converts orphaned data chains into `.CHK` fragments inside `FOUND.000` or truncates directory records in place, permanently overwriting clues that read-only recovery software could have read cleanly.
2. **Never reformat a drive to "fix" mount errors before scanning.**
   - If an `exFAT` or `FAT32` USB/SD drive fails to mount on macOS after an unsafe unplug, first test connecting it carefully (or inspecting its physical size in Disk Management / Disk Utility) without initializing or formatting it.
3. **Verify how your OS sees the physical device:**
   - **Windows (Read-Only Check):** Open **Disk Management** (`diskmgmt.msc`) to inspect reported capacity and partition labels without accepting format popups.
   - **macOS (Read-Only Check):** Run `diskutil list` in **Terminal** to inspect partition types and capacities cleanly without altering a single byte.

---

## 4. When to Stop DIY Troubleshooting

> [!CAUTION]
> **Physical Media Failure vs. File-System Corruption:**
> When Windows displays an unreadable volume or partition error, check whether the problem is logical or physical:
> - If the drive clicks, buzzes, overheats, drops offline mid-read, or shows `0 B` physical capacity in Disk Management / `diskutil list`, **the hardware itself is failing**.
> - Unplug failing drives immediately and consult a hardware data-recovery lab; software scans cannot read through failed drive heads or dead flash controllers.

---

## 5. Inspecting & Previewing Drives Safely with Drecov

When a readable storage device is physically healthy on **Windows** (`v2.1.5.0`) or **macOS 11.0 or later** (`v1.0.0.1`), [**PandaOffice Drecov**](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=file-systems) lets you evaluate recoverable files across HDDs, SSDs, external hard drives, USB flash drives, SD cards, and disk partitions without modifying the source volume:

- **Explore Both `File Location` and `File Type` Views:** Start with a standard scan (or **Lost Partition Recovery** / **Deep Scan Recovery** when directory records are missing after formatting). Where directory metadata survived, **File Location** preserves original folder trees; where cluster chains or directory headers were cleared, **File Type** groups discovered items by format (`Document`, `Pictures`, `Videos`, `Audio`, `Archives`) alongside **Filter** (`File Status`, `File Type`, `Date Modified`, `File Size`).
- **Preview First & Save to a Separate Drive:** Because feature availability, file recovery, and preview depend on your operating system, storage device, file format, and file condition, use the free trial to preview supported files when available. Saving recovered files requires a valid recovery license or available recovery credits—always select a **separate physical drive** (marked with a green shield icon) in `"Select the path to save the data"`.

---

## Authoritative References

- Microsoft Learn — [File Systems Overview (`NTFS`, `FAT32`, `exFAT` Comparison)](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems)
- Microsoft Learn — [Master File Table (`$MFT`) Technical Architecture](https://learn.microsoft.com/en-us/windows/win32/fileio/master-file-table)
- Apple Support — [File System Formats Available in Disk Utility on Mac](https://support.apple.com/guide/disk-utility/file-system-formats-dsku19ed921c/mac)
- PandaOffice Official Guide — [Formatted Drive & Partition Recovery Guide](https://drecov.pandaoffice.com/format-recovery.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=file-systems)
