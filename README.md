<div align="center">
  <a href="https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide">
    <img src="assets/logo.png" width="76" height="76" alt="PandaOffice Drecov Guide Icon">
  </a>

  <h1>Data Recovery Field Guides</h1>

  <p>
    <b>Practical, verifiable technical guides for safe DIY data recovery on Windows, macOS, and removable storage.</b><br>
    Learn what to do in the first 5 minutes after data loss, how file systems and SSD <code>TRIM</code> behave, how to validate restored files, and when to stop DIY attempts immediately.
  </p>

  <p>
    <code>CC-BY-4.0 Documentation</code> · <code>Read-Only Triage First</code> · <code>12 Complete Field Guides</code>
  </p>
</div>

---

> [!WARNING]
> **Emergency 4-Step Triage Checklist (Read Before Installing Anything):**
> 1. **Stop all writes immediately** on the affected partition, external hard drive, USB flash drive, or SD memory card.
> 2. **Check zero-risk built-in copies first:** Windows Recycle Bin / macOS Trash, OneDrive / iCloud / Google Drive web trash & version history, Windows File History, macOS Time Machine, and app-level *Recently Deleted* or AutoRecover folders.
> 3. **Screen for physical hardware failure:** If a drive clicks, grinds, overheats, disappears mid-read, or reports `0 B` physical capacity, **unplug and power it off immediately** — software scans cannot fix failing hardware and can worsen physical media damage.
> 4. **Use a separate destination drive:** Never download or install recovery software onto the affected volume, and always save recovered files to a **different physical storage device**.

---

## Complete Field Guides Index (12 Guides)

### Part I · Foundations, Emergency Triage & Scan Mechanics

| # | Field Guide | Core Engineering & Triage Topics |
| :---: | :--- | :--- |
| **01** | **[How Data Recovery Works](guides/how-data-recovery-works.md)** | Logical deletion vs. physical block overwrite, directory pointers vs. content signature carving, encryption & fragmentation boundaries. |
| **02** | **[What to Do Immediately After Deleting Important Files](guides/immediate-actions-after-deletion.md)** | First-60-second containment for removable drives vs. `C:` / `Macintosh HD`, zero-risk cloud & OS snapshot checks, target-drive setup. |
| **03** | **[Quick Scan vs. Deep Scan](guides/scan.md)** | Directory metadata parsing vs. sequential sector header carving, why deep-scanned files lose folder names, and why never to deep-scan failing disks. |
| **04** | **[Why Recovered Files Cannot Be Opened](guides/unreadable.md)** | Overwritten clusters under surviving filenames, `0x00` `TRIM` payloads, `165-byte` `~$` lock stubs, safe `PowerShell`/`xxd` 64-byte header checks. |

### Part II · Operating System & Storage Media Workflows

| # | Field Guide | Target Platform & Verifiable Steps |
| :---: | :--- | :--- |
| **05** | **[How to Recover Permanently Deleted Files on Windows](guides/windows.md)** | `Shift + Delete`, OneDrive web Recycle Bin, File History / Previous Versions, Microsoft `winfr` overview, and guided Windows preview workflow. |
| **06** | **[How to Recover Deleted Files on Mac](guides/mac.md)** | External `.Trashes`, Apple Photos & iCloud *Recently Deleted*, `tmutil` local APFS snapshots, `FileVault` boundaries, and macOS recovery steps. |
| **07** | **[How to Recover Photos from an SD Card](guides/sd-photos.md)** | Physical `LOCK` write-protect switch, dedicated USB card readers vs. `MTP`, `DCIM` vs. content views, full-frame zoom check before card reuse. |
| **08** | **[How to Recover Files from a Formatted USB Drive](guides/usb.md)** | Quick Format vs. zero-fill Full Format, rejecting OS *"Format disk"* prompts, diagnosing flash-controller failure (`0 B` / overheating), safe export. |

### Part III · SSDs, File Systems & High-Risk File Validation

| # | Field Guide | Storage Architecture & Post-Recovery Auditing |
| :---: | :--- | :--- |
| **09** | **[How SSD TRIM Affects Data Recovery](guides/ssd-trim.md)** | NAND erase blocks, `TRIM` / `Deallocate` & `DZAT` (`0x00` reads), internal SSDs vs. external USB bridges & memory cards, read-only `fsutil` checks. |
| **10** | **[NTFS vs. FAT32 vs. exFAT: How File Systems Affect Recovery](guides/file-systems-ntfs-fat32-exfat.md)** | `$MFT` data runs vs. cleared `FAT32` cluster chains vs. `exFAT` `NoFatChain` contiguous flags, and why running `chkdsk /f` first harms recovery. |
| **11** | **[How to Recover Deleted MP4 Videos](guides/mp4.md)** | `ISO/IEC 14496-12` (`ftyp`, `mdat`, end-of-file `moov` index), camera proxy `.LRV` vs. full-bitrate `4K` originals, 5-point timeline & audio scrubbing. |
| **12** | **[How to Recover Deleted Excel Files](guides/excel.md)** | `.xlsx` OpenXML `ZIP` (`50 4B 03 04`) vs. `.xls` vs. `165 B` `~$` lock stubs, Office `UnsavedFiles` & Version History, *Open and Repair* on duplicates. |

---

## Editorial Principles & Safety Scope

1. **Zero-Risk Methods First:** Every guide walks through built-in operating-system snapshots, cloud version history, and application caches before recommending any disk scan.
2. **Explicit Hardware Stop Conditions:** Software recovery only applies to healthy storage hardware suffering logical data loss. Every guide defines clear mechanical, thermal, and I/O red flags where DIY users must stop immediately.
3. **Preview & Sample Verification:** Finding a filename in a scan list is never proof of intact data. Always preview supported files when available and verify exported samples on a separate physical drive before trusting the result.
4. **No Proprietary Overclaims:** Recovery outcomes always depend on how much new data or `TRIM` activity occurred after deletion, the condition of the storage medium, the file format, and the operating system.

---

## Official Desktop Software, Companion Tools & Support

- 💿 **[Drecov Data Recovery — Official Releases (`PandaOffice/drecov-releases`)](https://github.com/PandaOffice/drecov-releases)** — Verified **Windows** (`v2.1.5.0`) and **macOS 11.0+** (`v1.0.0.1`) installers, `SHA-256` checksums, and 11-language product documentation.
- 🤖 **[Drecov AI Triage Skills (`PandaOffice/drecov-skills`)](https://github.com/PandaOffice/drecov-skills)** — 7 modular safety-first `SKILL.md` agent skills for Claude Code, Codex, Cursor, and Gemini / Antigravity.
- 🔍 **[File Signature Checker (`PandaOffice/file-signature-checker`)](https://github.com/PandaOffice/file-signature-checker)** — Open-source MIT offline browser &amp; Node.js CLI utility to inspect the first 64 magic bytes of recovered files locally.
- 🌐 **[Drecov Official Website](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide)** — Free trial download (scan, search, filter, and preview supported files when available; saving recovered files requires a valid recovery license or available recovery credits).
- 🛟 **[Customer Support Center](https://support.pandaoffice.com/support/contact?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide)** — Private technical assistance (please never post personal files, serial numbers, or order details in public GitHub repositories).

---

<div align="center">
  <sub>Maintained by <a href="https://www.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=recovery_guide"><b>PandaOffice</b></a> · Documentation licensed under <a href="LICENSE"><b>CC-BY-4.0</b></a></sub>
</div>
