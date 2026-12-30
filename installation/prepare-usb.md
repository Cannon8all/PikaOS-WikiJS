---
title: Prepare USB
description: 
published: true
date: 2026-12-27T21:56:09.490Z
tags: 
editor: markdown
dateCreated: 2026-12-25T01:26:01.421Z
---

# Prepare USB {#prepare-usb}

**Create a bootable USB drive for PikaOS installation using your preferred tool.** This guide covers ISO verification, USB writing methods, and tool comparison for media preparation. For BIOS/UEFI configuration and booting the installer, see [Boot settings](/installation/boot-settings).

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Why Verify the ISO? {#why-verify-the-iso}

**ISO integrity verification is critical** before creating install media:

- **File Integrity:** Confirms download completed without corruption
- **Authenticity:** Verifies official PikaOS image, not tampered
- **Reliability:** Prevents installation failures due to bad data

> 💡 **Tip:** Always verify the ISO checksum before writing to USB! A corrupted ISO will cause installation failures and wasted time.

For the full walkthrough, see [Verify the PikaOS ISO](/installation/verify-iso).

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Pre-flight Checklist {#pre-flight-checklist}

**Before creating install media, ensure you have:**

| Item                                  | Status | Notes                                 |
|:------------------------------------- |:------:|:------------------------------------- |
| **Correct PikaOS edition downloaded** | ☐      | Full ISO or Minimal ISO |
| **USB drive ≥8GB capacity**         | ☐      | USB 3.0+ recommended for speed      |
| **BIOS Secure Boot disabled**         | ☐      | Required for initial installation     |
| **Important data backed up**          | ☐      | USB will be completely erased       |

> ⚠️ **Warning:** All data on the USB drive will be permanently erased during creation. Back up any important files first.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Writing the ISO to USB Drive {#writing-the-iso-to-usb-drive}

Two methods write the image to a USB drive; the GUI one is recommended on Linux.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Method 1: GNOME Disks (GUI - Recommended for Linux) {#method-1-gnome-disks-gui---recommended-for-linux}

**Best for:** Beginners and GNOME desktop users

**Procedure:**

1. Open **Disks** application from your menu
2. Select your USB drive in the left panel
3. Click **⋮** menu → **Restore Disk Image...**
4. Browse to select your PikaOS ISO file
5. Click **Start Restoring**
6. Confirm when prompted

*Expected result:* Progress bar shows writing status, completion message appears when done.

> 💡 **Tip:** GNOME Disks automatically verifies the write after completion, providing extra assurance.


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Method 2: Balena Etcher (Cross-Platform) {#method-2-balena-etcher-cross-platform}

**Best for:** Users on Windows, macOS, or Linux who prefer GUI tools

**Procedure:**

1. Download and install [Balena Etcher](https://www.balena.io/etcher/)
2. Launch Etcher application
3. Click **Flash from file** → Select your ISO
4. Click **Select target** → Choose USB drive
5. Click **Flash!** to begin writing

*Expected result:* Three progress bars show validation, flashing, and completion with success message.

> 💡 **Tip:** Balena Etcher automatically validates the write process, reducing user error.


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Method 3: dd Command (Terminal - Advanced) {#method-3-dd-command-terminal---advanced}

**Best for:** Experienced users who prefer command-line tools or scripting automation

**Procedure:**

```bash
# Identify your USB device (look for size match)
lsblk

# Unmount the USB if mounted
sudo umount /dev/sdX1

# Write ISO to USB (replace X with correct letter, e.g., sdb)
sudo dd if=filename.iso of=/dev/sdX bs=4M status=progress conv=fdatasync

# Eject safely after completion
sudo eject /dev/sdX
```

*Expected output:*

```
filename.iso: 2.1 GB written in 3m 45s (6.2 MB/s)
dd: writing to '/dev/sdb': Broken pipe
```

> 💡 **Tip:** The `status=progress` flag shows real-time progress, and `conv=fdatasync` ensures data is fully written before completion.

**Critical warnings for dd method:**

- Double-check device name (`/dev/sdX`): writing to the wrong device can destroy data!
- Never run as root without necessity
- Have backups of important data on target system


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Method 4: Ventoy (Multi-Boot USB) {#method-4-ventoy-multi-boot-usb}

**Best for:** Users wanting multiple ISOs on one portable drive

**Procedure:**

1. Download [Ventoy](https://www.ventoy.net/en/download.html)
2. Install Ventoy to your USB drive (**this will erase all data!**)
3. Copy PikaOS ISO file(s) directly to the USB's FAT32 partition
4. Boot from USB → Ventoy boot menu appears → Select PikaOS ISO

*Expected result:* Ventoy boot menu with all ISOs listed, select PikaOS to install.

> 💡 **Tip:** Ventoy is excellent for tech enthusiasts who maintain a multi-boot recovery drive with various Linux distributions.


</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Tool Comparison Table {#tool-comparison-table}

| Tool              | Platform            | Best For                | Difficulty | Auto-Verify |
|:----------------- |:-------------------:|:----------------------- |:----------:|:-----------:|
| **GNOME Disks**   | Linux (GNOME)       | Beginners, GNOME users  | Easy       | ✅ Yes       |
| **Balena Etcher** | Windows/macOS/Linux | Cross-platform GUI      | Easy       | ✅ Yes       |
| **dd command**    | Linux/Unix          | Advanced use, scripting | Medium     | ❌ No        |
| **Ventoy**        | All platforms       | Multi-boot USB setup    | Medium     | ⚠️ Partial   |

> 💡 **Tip:** For first-time users, GNOME Disks or Balena Etcher provide the best balance of ease and reliability.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## After Writing: Verify Bootability {#after-writing-verify-bootability}

**Before installing, test that your USB boots correctly:**

1. Insert USB into target system
2. Reboot and access boot menu (typically F12, Esc, or Del)
3. Select USB drive from boot options
4. **Expected result:** PikaOS boot menu appears with bird logo

*If it doesn't boot:*

- Re-write the ISO using a different method
- Verify MD5 checksum first
- Check BIOS/UEFI settings (Secure Boot disabled, UEFI mode)
- Try a different USB port or drive

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Quick Reference: Recommended Workflow {#quick-reference-recommended-workflow}

1. **Download ISO** from official PikaOS site
2. **Verify MD5 checksum** before proceeding
3. **Choose writing tool** based on your experience level
4. **Write to USB drive** (8GB+ recommended)
5. **Test bootability** on target system
6. **Configure BIOS/UEFI** settings as needed
7. **Begin installation** once boot menu appears

> 💡 **Tip:** Once your bootable USB is ready, continue with [Boot settings](/installation/boot-settings) for the complete boot procedure.

</div>
