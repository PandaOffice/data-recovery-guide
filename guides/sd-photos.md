# How to Recover Photos from an SD Card

[← Back to Guides Index](../README.md)

You finish a shoot, pull the SD or microSD card from your camera, drone, or audio recorder, and discover that yesterday's `DCIM` subfolder is empty—or that someone accidentally tapped *Delete All* or *Format* in the camera menu.

Before installing any utility or taking a single "test shot," remove the card and set it aside. Once files are deleted or quick-formatted on a memory card, the camera treats those flash blocks as free space. Recording even one new burst of photos or a five-second video clip can permanently overwrite portions of your lost shoot.

> [!IMPORTANT]
> **Scope & Preconditions:** This guide covers removable **SD, SDHC, SDXC, and microSD cards** that a dedicated card reader detects reliably with the expected capacity. If a microSD card was formatted as **encrypted internal ("Adoptable") storage** inside an Android phone, a desktop PC cannot decrypt the card independently—keep the phone and card paired and follow the phone manufacturer's instructions.

---

## 1. Lock the Card & Record Shoot Details First

1. **Power off the camera before removing the card.** Pulling a card while a camera LED is blinking can corrupt the active directory table.
2. **Engage the physical write-protect switch.** On full-size SD cards (or full-size microSD adapters), slide the small plastic tab on the left edge **downward toward `LOCK`**. While software should still treat the card strictly read-only, the mechanical switch prevents Windows or macOS from creating hidden metadata files (such as `.Spotlight-V100` or `System Volume Information`) the moment you plug the card in.
3. **Never accept "Format Disk" or in-camera repair prompts.** If your computer says *"You need to format the disk before you can use it"* or *"The disk you attached was not readable"*, click **Cancel** or **Ignore**.
4. **Jot down shoot anchors on another device:**
   - Approximate time window and number of missing shots;
   - Camera folder naming pattern (for example, `DCIM/100CANON`, `101MSDCF`, `100NIKON`, or `DJI_001`);
   - File types captured (`JPG` / `JPEG`, `WEBP`, `PNG`, `TIFF`, camera raw pairs, or `MP4` / `MOV` clips);
   - Crucially, whether **In-Camera Low-Level Format** was selected. Many cameras (notably Canon and Sony models when *"Low Level Format"* is checked) send an `SD_ERASE` command that clears flash blocks to `0x00` or `0xFF`, whereas a standard delete or standard quick format usually leaves image data intact in unallocated clusters.

---

## 2. Check Existing Backups & Dual-Slot Copies

Before scanning the card itself, rule out simpler copies that may already exist:

- **Dual-card camera slots:** Check Slot 2 if your camera body was configured for *Backup / Simultaneous Recording* or *RAW to Slot 1 + JPEG to Slot 2*.
- **Wireless companion apps & cloud auto-upload:** Check camera companion apps on your phone/tablet, Apple Photos / Google Photos / Lightroom *Recently Deleted*, and the last import folder on your laptop (searching by capture date rather than filename alone).
- **Verify full resolution:** Remember that smartphone companion apps sometimes transfer lightweight `2 MP` (`1620 × 1080`) preview JPEGs rather than `24–60 MP` originals. Keep any preview copies safe while you look for full-resolution files on the card.

---

## 3. Screen the Card & Reader for Hardware Trouble

Always connect the card through a **dedicated USB 3.0+ card reader** rather than connecting the camera body via USB cable:
- Many cameras connect over `MTP` / `PTP` (Media Transfer Protocol), which hides raw block-device access from desktop data-recovery software and drains the camera battery mid-scan.
- Open **Windows Disk Management** or **macOS Disk Utility** and verify that the card displays its normal physical capacity (for example, ~`59.4 GB` for a `64 GB` card or ~`119 GB` for a `128 GB` card).

> [!CAUTION]
> **When to Stop DIY SD Card Recovery:**
> Disconnect the card immediately and stop all software attempts if:
> - The card shows `0 MB` / `No Media` across multiple known-good USB card readers;
> - The card repeatedly disconnects and reconnects every few seconds during reads;
> - The plastic casing is cracked, bent, or salt-water corroded, or the card grows abnormally hot to the touch within seconds.
>
> Monolithic NAND memory cards with failing internal controllers can fail permanently under sustained read stress; irreplaceable commercial or wedding shoots on electrically failing cards require specialized chip-off lab recovery.

---

## 4. Prepare a Separate Destination Drive

Never save recovered photographs back onto the same SD card. Before starting a scan:
1. Ensure your computer's internal drive or a separate external SSD/HDD has **more free space than the SD card's capacity** (for example, at least `80–100 GB` free when recovering a full `64 GB` card so you have room for duplicate candidates).
2. Create a clean output folder such as `Pictures_Recovery_Audit/Test_Samples` and `Pictures_Recovery_Audit/Full_Export`.

---

## 5. Scan, Filter & Preview Photos Step by Step

Following the official [Drecov SD Card Data Recovery tutorial](https://drecov.pandaoffice.com/sd-card-data-recovery.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=sd-card) on **Windows** (`v2.1.5.0`) or **macOS 11.0 or later** (`v1.0.0.1`), work from broad to narrow without writing anything to the card:

1. **Open `SD Card Recovery` mode and start scanning:** Launch [**PandaOffice Drecov**](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=sd-card) on your computer's internal drive. Click **SD Card Recovery** under *Lost Data Recovery* in the left sidebar (click the top-right **Refresh** icon if you just plugged in the card reader), select your memory card by capacity and drive label, and click **Scan**. When `"Scan Completed!"` appears, click **`"Go to Recover"`**—or run **Deep Scan Recovery** from the left sidebar if the card was formatted in-camera.
2. **Inspect both `File Location` and `File Type` views:**
   - First check **File Location -> `DCIM`** (and camera subfolders) to see whether original folder trees and sequential filenames (such as `DSC_0412.JPG`) survived.
   - Next switch to **File Type -> Pictures** (`JPG`, `JPEG`, `PNG`, `TIFF`, `WEBP`, `GIF`, `BMP`) and **Videos** (`MP4`, `MOV`), using **Filter** (`File Type`, `Date Modified`, `File Size`) to hide tiny thumbnails. Photos discovered via content scanning after formatting may carry generic names under `Reconstructed` / `File Path Lost`, so checking both tabs ensures nothing is missed.

![Filtering recovered photo thumbnails by file type](../assets/win-3-results.png)

3. **Preview representative shots with `1:1` zoom and rotation:** Double-click sample images from the beginning, middle, and end of the missing shoot to open **File Preview** when available. Use the built-in zoom (`1:1`) and rotation controls to confirm crisp detail all the way to the bottom edge of the frame (partially overwritten JPEGs often show a clean thumbnail while the lower frame is gray or shifted).

![Inspecting full-frame image preview before recovery](../assets/win-4-preview.png)

4. **Save to your computer's drive (never back to the SD card):** Saving recovered files in Drecov requires a valid recovery license or available recovery credits. Tick your target shots, click **`"Recover"`**, and in `"Select the path to save the data"` choose your separate internal or external folder (marked with a green shield icon), keeping **Eliminate damaged files** and **Restore file path** checked as needed. Export a small test batch first, verify full pixel resolution in your photo editor, and then save the remaining set.

---

## 6. Post-Recovery Verification & Card Retirement

- **Verify pixel dimensions and EXIF data:** Right-click exported photos (*Properties -> Details* on Windows, or *Get Info* on macOS) to distinguish full-resolution camera originals (for example, `6000 × 4000 px`, `8–15 MB`) from small embedded camera thumbnails (`160 × 120 px` or `1616 × 1080 px`, `< 300 KB`) that recovery scans also uncover.
- **Keep the SD card untouched until dual-backed-up:** Only format or reuse the SD card *after* you have verified your restored photos and copied them onto two independent storage drives. Retire any memory card that exhibited read slowdowns or unexpected file corruption.

---

## Authoritative References

- Microsoft Support — [Windows File Recovery Official Guide (Removable Media & SD Cards)](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-file-recovery)
- Apple Support — [File System Formats Available in Disk Utility (`ExFAT` & `MS-DOS FAT`)](https://support.apple.com/guide/disk-utility/file-system-formats-dsku19ed921c/mac)
- PandaOffice Official Guide — [SD Card Data Recovery Software & Tutorials](https://drecov.pandaoffice.com/sd-card-data-recovery.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide&utm_term=sd-card)
