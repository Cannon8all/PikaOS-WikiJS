---
title: Guided Installation
description: 
published: true
date: 2026-12-27T21:48:31.356Z
tags: 
editor: markdown
dateCreated: 2026-12-27T18:30:13.236Z
---

# Guided Installation {#guided-installation}

**Complete walkthrough of the PikaOS installer, step by step.** From the first Welcome screen to the final review, this guide covers every page of the installer: partitioning, Secure Boot, swap, the rEFInd boot menu, your desktop choice, layout and software selection.

> ⚠️ **BACKUP WARNING:** Before installing, it is your responsibility to back up all data. The installation erases all data on the selected drives and cannot be undone.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 1</span>
## Welcome {#step-1-welcome}

</div>

The installer opens on the Welcome screen: "Install PikaOS, or explore the live desktop first."

- **Try live session**: boot into a full PikaOS desktop from the USB without touching your disks. Use this first if you want to check Wi-Fi, graphics or hardware compatibility.
- **Begin installation**: start the guided installer right away.

![The PikaOS Installer Welcome screen with the Try live session and Begin installation buttons](/installer-images/installer-welcome.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 2</span>
## Language {#step-2-language}

</div>

Pick your language and region. This sets the installer's interface language, the keyboard conventions used in later steps, and the system locale for your installed system.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 3</span>
## Keyboard {#step-3-keyboard}

</div>

Select your physical keyboard layout and variant (for example `English (US)`, or a layout such as `Belgian (comma)` or `German`). The installer usually detects the layout automatically. Verify it matches your physical keyboard, and test it in the provided test field if offered. Getting this right here matters: everything you type later, including passwords, uses this layout.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 4</span>
## Timezone {#step-4-timezone}

</div>

Search for a nearby city to set your local time. Searching by city is more reliable than picking a region, and the result gives you your UTC offset and whether daylight saving applies.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 5</span>
## Destination {#step-5-destination}

</div>

This is the most important page of the installer: it decides what gets written to which disk. Take your time here.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Partitioning Mode {#partitioning-mode}

Choose how the installer lays out the disk:

| Option | Description | Best For |
| :--- | :--- | :--- |
| **Erase disk** | Wipes the selected drive and installs PikaOS on it, with optional advanced settings | Most users, fresh installs and single-boot systems |
| **Install alongside** | Shrinks an existing system (typically Windows) and installs PikaOS in the free space, keeping both | Dual-boot users who want a guided split |
| **Manual partitioning** | Manual control over every partition and mount point | Advanced users, custom configurations |

Pick the target disk in the **Choose an option** dropdown (hit **Refresh** if the list looks stale). The disk list shows device, type (NVMe/SATA SSD/HDD), capacity and used space.

![The PikaOS Installer Destination page showing Erase disk, Install alongside and Manual partitioning, the root filesystem choice, Set up Secure Boot and Advanced options](/installer-images/installer-destination.png)


> ⚠️ **Warning:** Double-check you've selected the correct drive! Installing to the wrong disk will erase all data on that device permanently.


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Root Filesystem {#root-filesystem}

Pick the filesystem for the root partition. XFS is selected by default.

| Filesystem | Default | Features | Best For |
| :--- | :---: | :--- | :--- |
| **XFS** | ✅ Selected | High-performance for large files, mature and stable | Performance-focused desktops, media workloads |
| **EXT4** | ❌ | Traditional, stable, widely supported | Maximum compatibility, simplicity |
| **BTRFS** | ❌ | Copy-on-write, built-in snapshots, compression | Users who want automatic backup and recovery features |



</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Home Directory {#home-directory}

Choose whether your home directory lives on the same filesystem as the system or on its own partition:

- **Same filesystem** (default): root and `/home` share one partition; the simplest option and the right pick for most users
- **Separate partition**: `/home` gets its own partition, keeping user data apart from the system files


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Full-Disk Encryption (LUKS) {#full-disk-encryption-luks}

Tick **Encrypt root and /home with LUKS** if you want full-disk encryption for root and home.

![The Encrypt root and /home with LUKS checkbox with the encryption passphrase and confirm encryption passphrase fields](/installer-images/installer-luks.png)


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Set Up Secure Boot {#set-up-secure-boot}

Tick **Set up Secure Boot** on the Destination page to enroll the PikaOS Secure Boot key during installation.

- Type a **one-time password** twice. It is used only on the blue MOK Manager screen after the first reboot. Something simple is fine.
- The password must only use characters from a **US keyboard layout**, since that is all the MOK Manager screen understands.
- Optionally tick **Start in anti-cheat mode by default** if you want the system to boot into the anti-cheat lockdown entry every time. See [Anti-Cheat (EAC v2)](/gaming/anti-cheat) for what that mode does.

The full Secure Boot flow, including what happens on the MOK Manager screen after reboot, is covered in the [Secure Boot guide](/guides/secure-boot).

![The Set up Secure Boot checkbox with its password fields and the Start in anti-cheat mode by default option](/installer-images/installer-secure-boot.png)



</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Advanced Options / MSI BOOTX64 {#advanced-options}

Click **"Advanced Options"** to fine-tune swap, the boot menu and boot compatibility before installation begins.

#### Swap {#swap}

Choose how virtual memory (swap) is configured:

| Option | Default | Description | Best For |
| :--- | :---: | :--- | :--- |
| **None / zram** | ✅ Selected | Compressed RAM-based swap, no disk file | Most users, SSD longevity |
| **Half RAM** | ❌ | Swap file = half of installed RAM | Systems with less memory |
| **Equal RAM** | ❌ | Swap file = full installed RAM | Low-RAM systems, hibernation |
| **Custom** | ❌ | Manual swap size | Advanced users, specific needs |

Zram (the default) keeps swap in compressed RAM: faster than disk-based swap, no extra SSD wear, and it adapts to memory pressure automatically. Only pick a traditional swap file if you have little RAM or need hibernation. Hibernation requires swap at least as large as your RAM.

> 💡 **Tip:** For most machines with 8GB RAM or more, leave **None / zram** as is.

#### rEFInd Boot Menu {#refind-boot-menu}

PikaOS uses rEFInd as its bootloader. Set how the boot menu behaves:

| Option | Behavior |
| :--- | :--- |
| **Boot immediately** | No menu; the default entry boots straight away. Single-boot users can pick this for the fastest startup |
| **Always show** | The full rEFInd menu appears at every boot and waits for you. Dual-boot users usually want this so Windows stays reachable |
| **Timed menu** | The menu appears with a countdown and auto-boots the default entry when the timeout expires. Set the countdown using the **Boot menu timeout (seconds)** stepper (− / +) |

![The rEFInd boot menu with Always show, Timed menu and Boot immediately, the Boot menu timeout (seconds) stepper and the BOOTX64 mode (MSI compatibility) checkbox](/installer-images/installer-refind-menu.png)

#### BOOTX64 Mode (MSI Compatibility) {#bootx64-mode-msi-compatibility}

If you have an **MSI motherboard**, tick the **BOOTX64 mode (MSI compatibility)** checkbox in the advanced options (see the screenshot above) and continue with the installation as normal.


> ⚠️ **IMPORTANT for MSI motherboards:** MSI's UEFI implementation needs this setting or the system may fail to boot after installation ("No bootable device", despite correct BIOS settings).


</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 6</span>
## Choose Your Desktop {#step-6-choose-your-desktop}

</div>

Pick the desktop environment you install first. The installer offers two:

| Desktop | Style | Notes |
| :--- | :--- | :--- |
| **Zoolander with Otter Shell** | Tiling, scrolling or floating windows | PikaOS-native compositor; bar, launcher, notifications and settings come from Otter Shell. Panels go where you want, colors follow your wallpaper, Lua config reloads on save. |
| **KDE Plasma** | Traditional desktop | Familiar and highly adjustable, the most Windows-like option out of the box. |

Once PikaOS is installed you can add other desktop environments or window managers, **GNOME, COSMIC, Hyprland, Niri or Mango**, in the [PikaOS Welcome app](/system-basics/pika-welcome) via **Welcome → Setup → Switch desktop**. They all run on the same PikaOS base and update with the rest of the system; the old desktop stays installed in case you want it back. The full comparison is on the [Desktop Editions](/getting-started/editions) page.

![The Choose your desktop page with the Zoolander and KDE Plasma cards](/installer-images/installer-desktop.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 7</span>
## Choose Your Layout {#step-7-choose-your-layout}

</div>

Pick where your panels sit and how new windows are arranged. The installer lists the layouts under **Panels**: Otter (default), Classic, Eleven, GNOME 2, PineApple, Unity and Vertical. This is the same set as the [Otter Layouts](/customization/otter-layouts) page, so you choose a complete interface style (top bar, bottom taskbar, dock on one side, and so on) instead of configuring panels by hand.

You can change both later in the layout picker or in the **Zoolander Settings** menu.

The change takes effect straight away, with no logout or restart required.

![The Choose your layout page with the Panels section: Otter, Classic, Eleven, GNOME 2, PineApple, Unity and Vertical](/installer-images/installer-layout.png)

Below the panels, the **Windows** section chooses how new windows are arranged: Dwindle (default), Master, Grid, Monocle, Spiral, Scrolling, Floating, Canvas, Side Shelves, Islands, Lanes, Accordion, Workbench, Pairs and Anchors. Each pick shows a one-line behaviour note. Dwindle, for instance, splits the focused tile in two for every new window.

![The Windows section of the layout page: Dwindle, Master, Grid, Monocle, Spiral, Scrolling, Floating, Canvas, Side Shelves, Islands, Lanes, Accordion, Workbench, Pairs and Anchors](/installer-images/installer-layout-windows.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 8</span>
## Choose Your Software {#step-8-choose-your-software}

</div>

Pick the software you want installed alongside the system:

- **Web browser**: pick **Chromium** (default), **Firefox**, or **Skip for now** if you would rather install a browser yourself later.
- **Optional software**: toggle the ready-made stacks you want: **Gaming** (launchers, Wine and gaming tools) and **Office** (documents, spreadsheets and presentations).

> 💡 **Tip:** Everything chosen here is installed during the setup phase. You can add or remove anything later from the [Welcome app](/system-basics/pika-welcome) or the terminal; see [Additions to Debian](/advanced-and-internals/additions) for the full list of meta packages.

![The Choose your software page with the browser choice and the Gaming and Office toggles](/installer-images/installer-software.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 9</span>
## Review Your Installation {#step-9-review-your-installation}

</div>

The installer presents a summary of every choice:

- [ ] Correct disk selected (double-check capacity and name)
- [ ] Partitioning mode matches your plan (erase disk / alongside / manual)
- [ ] Secure Boot enabled and password remembered (if chosen)
- [ ] Home directory setup as desired
- [ ] Swap, rEFInd and BOOTX64 settings match your machine
- [ ] Desktop, layout and software choices as intended
- [ ] Nvidia drivers are automatically detected, also for Nvidia Legacy cards


> ⚠️ **Note:** Both ISOs work with NVIDIA cards. The installer detects the card and picks the driver: newer cards get the current open driver, older cards that need the 580 driver get it together with the LTS kernel. The live desktop on the Full ISO does the same. There is no separate Standard or NVIDIA ISO to choose.

![The Review your installation summary panel with the red Erase and install button](/installer-images/installer-review.png)

> ⚠️ **Warning:** When everything looks right, press the red **Erase and install** button. The installer then partitions the disk, copies files and shows progress (typically a few minutes); when it finishes, the system reboots into your new installation. **All data on this drive will be erased**

</div>

# What's Next {#whats-next}

- **[Post-Install Setup](/installation/post-install)**: first-boot wizard, updates and recommended setup
- **[PikaOS Welcome App](/system-basics/pika-welcome)**: switch desktops, install apps and configure the system
- **[Secure Boot guide](/guides/secure-boot)**: what happens on the MOK Manager screen after reboot