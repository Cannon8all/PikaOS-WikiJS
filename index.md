---
title: Index
description: Index of all PikaOS documentation pages, grouped by topic.
published: true
date: 2026-12-29T05:52:01.625Z
tags: 
editor: markdown
dateCreated: 2026-12-12T18:59:01.200Z
---

# PikaOS Documentation {#pikaos-documentation}

**PikaOS is a rolling-release Linux distribution built on Debian Sid, optimized for gaming, content creation, and daily use.** It ships an x86-64-v3/O3/LTO-optimized package repository, a custom performance kernel with CachyOS patches and switchable SCX schedulers, and a self-maintained graphics stack (latest Mesa, NVIDIA, ROCm, CUDA, OneAPI) so Windows games run out of the box.

## Get PikaOS

PikaOS ships just two ISO versions: the **Full ISO** and the **Minimal ISO**. There is no separate Standard or NVIDIA ISO, and the desktop environment is chosen by the installer.

<div style="display:flex; flex-wrap:wrap; gap:12px;">

<a href="https://pika-os.com/#editions" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; text-decoration:none; color:#e8eaed;">
<div style="font-weight:700; font-size:17px; margin:0 0 6px;">Full ISO</div>
<div style="font-size:13px; color:#9aa4b0;">Browsers, office suite, gaming apps, and NVIDIA drivers included</div>
<div style="font-size:12px; color:#ffde34; margin-top:8px; font-weight:700;">Download →</div>
</a>

<a href="https://pika-os.com/#editions" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; text-decoration:none; color:#e8eaed;">
<div style="font-weight:700; font-size:17px; margin:0 0 6px;">Minimal ISO</div>
<div style="font-size:13px; color:#9aa4b0;">Bare base system; desktops and apps are downloaded during install</div>
<div style="font-size:12px; color:#ffde34; margin-top:8px; font-weight:700;">Download →</div>
</a>

</div>

**Start here if you are installing:** the Installation group below is the reading order, and the BIOS Checklist comes first on day zero.

The iso detects your GPU and picks the driver, and older NVIDIA cards get the 580 driver with the LTS kernel. See [Which ISO to Download](/getting-started/which-iso) and the [Editions Guide](/getting-started/editions) to choose.

---

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Documentation

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Getting Started

- [Introduction](/getting-started/intro): What PikaOS is, core specifications, and quick-start checklist
- [Editions Guide](/getting-started/editions): Choose Zoolander, GNOME, KDE, Hyprland, Niri, or COSMIC
- [Which ISO to Download](/getting-started/which-iso): Full vs minimal ISO, and which desktops the installer offers
- [BIOS Checklist](/getting-started/bios-checklist): Prepare firmware before install: Secure Boot, CSM, SATA mode

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Installation

<span style="background:#3a4049; color:#e8eaed; border-radius:6px; padding:3px 8px; font-weight:700; font-size:12px; display:inline-block; margin:6px 0;">Read in order</span> overview → prepare USB → install → post-install.

- [Installation Overview](/installation/overview): What you need before installing, phase-by-phase summary
- [Prepare USB](/installation/prepare-usb): Verify checksum, write ISO to USB
- [Boot settings](/installation/boot-settings): Boot from the USB into the installer
- [Verify the PikaOS ISO](/installation/verify-iso): Check the download's MD5/SHA-256 checksum before writing it to USB
- [Guided Installation](/installation/guided-installation): Step-by-step automated partitioning and install
- [Post-Install Setup](/installation/post-install): First steps after installation: updates, repositories, wizard

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### System Basics

- [Pikman CLI](/system-basics/pikman-cli): Command-line package management (APT + Flatpak)
- [Pikman GUI](/system-basics/pikman-gui): Graphical software and update manager
- [Repositories](/system-basics/repositories): Configure package sources: Nest, Raven/Pigeon, Parrot, Cockatiel
- [PikaOS Welcome App](/system-basics/pika-welcome): First-boot configuration assistant
- [Kernel Manager](/system-basics/kernel-manager): Switch kernel versions and SCX schedulers
- [PikaPaste](/system-basics/pika-paste): Securely share logs and command output
- [Device Manager](/system-basics/pikaos-device-manager): Hardware detection and one-click driver management

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Hardware & Drivers

- [NVIDIA Drivers](/hardware-and-drivers/nvidia-drivers): Install and configure NVIDIA graphics
- [Intel/AMD Drivers](/hardware-and-drivers/intel-amd-drivers): Open-source driver setup and profiles
- [NVIDIA 580 Legacy Setup](/hardware-and-drivers/nvidia-580-legacy-setup): Legacy GPU support (GTX 580 and similar)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Gaming

- [Gaming: Wayland or xwayland?](/gaming/basic-gaming-guide): Wayland vs Xwayland and what to set for Proton and native games in Steam
- [Gaming on PikaOS](/gaming/gaming-on-pikaos): Complete gaming overview: Proton versions, launch commands, Gamescope
- [Anti-Cheat (EAC v2): Fortnite and Other EAC Games](/gaming/anti-cheat): Play Fortnite and other EAC games
- [falcond](/gaming/falcond): Automatic game optimization daemon with per-game profiles
- [Falcon Gamemode](/gaming/falcon-gamemode): Manual performance optimization utility
- [NVIDIA DLSS Switcher](/gaming/nvidia-dlss-switcher): Update and toggle DLSS versions per game
- [AMD FSR4 Switcher](/gaming/amd-fsr4-switcher): Enable FSR4 upscaling on AMD GPUs

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Customization

- [GNOME Layouts](/customization/gnome-layouts): Switch between Windows, macOS, Unity, and GNOME layouts
- [Otter Layouts](/customization/otter-layouts): Switch between Otter, Classic, Eleven, GNOME 2, PineApple, Unity, and Vertical layouts

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Guides

- [Secure Boot](/guides/secure-boot): Enable Secure Boot with MOK enrollment
- [Automount Disks](/guides/automount-disks): Configure persistent automatic disk mounting
- [Chroot from a Live ISO](/guides/chrooting-from-a-live-iso): Repair a broken system from a live environment
- [Manual Dual Boot with Windows](/guides/manual-dual-boot-with-windows): Install PikaOS alongside Windows
- [Niri Guide](/guides/niri-guide): Configure the Niri compositor
- [Noctalia Shell (Niri)](/guides/noctalia-niri): Noctalia shell setup for Niri
- [Niri Otter Shell](/guides/otter-shell-niri): Otter-Shell setup for Niri
- [Hyprland Guide](/guides/hyprland-guide): Configure the Hyprland compositor and keybindings
- [Noctalia Shell (Hyprland)](/guides/noctalia-hyprland): Noctalia shell setup for Hyprland
- [Hyprland Otter Shell](/guides/otter-shell-hyprland): Otter-Shell setup for Hyprland
- [Winboat Podman (Recommended)](/guides/winboat): Run Windows applications in containers
- [Winboat Docker](/guides/winboat-docker): Run Windows applications in containers with Docker
- [CUPS Printers](/guides/cups-printers): Printer and scanner support
- [DualSense Controller Fix](/guides/dualsense-controller-fix): Stop the DualSense touchpad acting as a mouse
- [Snapper + Btrfs](/guides/snapper-btrfs): Automatic snapshots and boot-entry rollback
- [3rd-Party Debian Repositories](/guides/3rd-party-debian-repos): Safely add external repositories with valid codenames

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Troubleshooting

<span style="background:#3a4049; color:#e8eaed; border-radius:6px; padding:3px 8px; font-weight:700; font-size:12px; display:inline-block; margin:6px 0;">Entry point</span> Start with the common steps page: it covers terminal access, boot failures and bluescreens, greeter issues, keyboard problems, legacy NVIDIA cards, and supergfxctl/rEFInd recovery.

- [Common Troubleshooting Steps](/common-faults/common-troubleshooting-steps): Fixes for failed updates, broken display managers, keyboard problems, and graphical lockouts
- [Blender Title Bars](/common-faults/blender-title-bars): Wayland title bar fix for GNOME
- [Booster SCSI LUKS Crash](/common-faults/booster-scsi-luks-crash): Boot failure workaround
- [GTK3 Themes Don't Stick](/common-faults/gtk3-themes-dont-stick): Theme persistence fix
- [KWin Freezing (AMD RA24)](/common-faults/kwin-ra24-freezing): Wayland compositor freeze fix
- [LACT Stuttering](/common-faults/lact-stuttering): Fan control stutter fix
- [NVIDIA GTK/GSK Crash](/common-faults/nvidia-gtk-gsk-crash): Application crash fix
- [Suspend/Wake Fix](/common-faults/suspend-wake-fix): Resume-from-sleep issues

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Advanced & Internals

- [What PikaOS Changes from Debian](/advanced-and-internals/what-pikaos-changes-from-debian): System modifications overview
- [Default Configuration](/advanced-and-internals/default-configuration): Default system settings reference
- [Bootloader & Initramfs](/advanced-and-internals/bootloader-and-initramfs): Technical bootloader and initramfs details
- [Additions to Debian](/advanced-and-internals/additions): Additional packages, tools, and repositories

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Contributing & Community

- [Getting Involved](/getting-involved/overview): All ways to participate: development, design, docs, community
- [Documentation Guidelines](/getting-involved/documentation-guidelines): Writing standards for wiki contributors
- [Translate with Weblate](/getting-involved/translate-weblate): Localize PikaOS
- [Feedback & Support](/getting-involved/feedback): Report issues and suggest improvements

</div>

</div>

---

## Support

- **Website & downloads:** [pika-os.com](https://pika-os.com)
- **Discord community:** [discord.gg/Ky4tUXkMZE](https://discord.gg/Ky4tUXkMZE)
- **Source code & packages:** [git.pika-os.com](https://git.pika-os.com)
- **Report a wiki problem:** [Feedback & Support](/getting-involved/feedback)