---
title: "Preview 4: Numbered path with pills"
description: "Numbered path layout for the wiki index."
published: true
date: 2026-12-29T06:00:00.000Z
tags:
editor: markdown
dateCreated: 2026-12-29T06:00:00.000Z
---

# PikaOS Documentation {#pikaos-documentation}

**PikaOS is a rolling-release Linux distribution built on Debian Sid, optimized for gaming, content creation, and daily use.** It ships an x86-64-v3/O3/LTO-optimized package repository, a custom performance kernel with CachyOS patches and switchable SCX schedulers, and a self-maintained graphics stack (latest Mesa, NVIDIA, ROCm, CUDA, OneAPI) so Windows games run out of the box.

New to PikaOS? Start with the [Introduction](/getting-started/intro), then follow the [Installation](#installation) section in order. Every page below is listed exactly once, grouped by topic.

---

## Get PikaOS

PikaOS ships just two ISO versions: the **Full ISO** and the **Minimal ISO**. There is no separate Standard or NVIDIA ISO, and the desktop environment is chosen by the installer.

- **Full ISO:** Browsers, office suite, gaming apps, and NVIDIA drivers included. [Download](https://pika-os.com/#editions).
- **Minimal ISO:** Bare base system; desktops and apps are downloaded during install. [Download](https://pika-os.com/#editions).

The iso detects your GPU and picks the driver, and older NVIDIA cards get the 580 driver with the LTS kernel. See [Which ISO to Download](/getting-started/which-iso) and the [Editions Guide](/getting-started/editions) to choose.

---

## Documentation

**Jump to:** <a href="#getting-started" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🚀 Getting Started</a> <a href="#installation" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">💿 Installation</a> <a href="#system-basics" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🧰 System Basics</a> <a href="#hardware--drivers" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🖥️ Hardware & Drivers</a> <a href="#gaming" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🎮 Gaming</a> <a href="#customization" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🎨 Customization</a> <a href="#guides" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🧭 Guides</a> <a href="#troubleshooting" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🛠️ Troubleshooting</a> <a href="#advanced--internals" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">⚙️ Advanced & Internals</a> <a href="#contributing--community" style="display:inline-block; padding:2px 10px; border:1px solid #2C6E7F; border-radius:999px; color:#2C6E7F; text-decoration:none; font-size:13px;">🤝 Contributing & Community</a>

### 🚀 Getting Started

- **Introduction:** What PikaOS is, core specifications, and quick-start checklist
- **Editions Guide:** Choose Zoolander, GNOME, KDE, Hyprland, Niri, or COSMIC
- **Which ISO to Download:** Full vs minimal ISO, and which desktops the installer offers
- **BIOS Checklist:** Prepare firmware before install: Secure Boot, CSM, SATA mode

### 💿 Installation

Read in order: overview → prepare USB → install → post-install.

1. **Installation Overview.** What you need before installing, phase-by-phase summary
2. **Prepare USB.** Verify checksum, write ISO to USB
3. **Boot settings.** Boot from the USB into the installer
4. **Verify the PikaOS ISO.** Check the download's MD5/SHA-256 checksum before writing it to USB
5. **Guided Installation.** Step-by-step automated partitioning and install
6. **Post-Install Setup.** First steps after installation: updates, repositories, wizard

### 🧰 System Basics

- **Pikman CLI:** Command-line package management (APT + Flatpak)
- **Pikman GUI:** Graphical software and update manager
- **Repositories:** Configure package sources: Nest, Raven/Pigeon, Parrot, Cockatiel
- **PikaOS Welcome App:** First-boot configuration assistant
- **Kernel Manager:** Switch kernel versions and SCX schedulers
- **PikaPaste:** Securely share logs and command output
- **Device Manager:** Hardware detection and one-click driver management

### 🖥️ Hardware & Drivers

- **NVIDIA Drivers:** Install and configure NVIDIA graphics
- **Intel/AMD Drivers:** Open-source driver setup and profiles
- **NVIDIA 580 Legacy Setup:** Legacy GPU support (GTX 580 and similar)

### 🎮 Gaming

- **Gaming on PikaOS:** Complete gaming overview: Proton versions, launch commands, Gamescope
- **Anti-Cheat (EAC v2): Fortnite and Other EAC Games:** Play Fortnite and other EAC games
- **falcond:** Automatic game optimization daemon with per-game profiles
- **Falcon Gamemode:** Manual performance optimization utility
- **NVIDIA DLSS Switcher:** Update and toggle DLSS versions per game
- **AMD FSR4 Switcher:** Enable FSR4 upscaling on AMD GPUs

### 🎨 Customization

- **GNOME Layouts:** Switch between Windows, macOS, Unity, and GNOME layouts
- **Otter Layouts:** Switch between Otter, Classic, Eleven, GNOME 2, PineApple, Unity, and Vertical layouts

### 🧭 Guides

- **Secure Boot:** Enable Secure Boot with MOK enrollment
- **Automount Disks:** Configure persistent automatic disk mounting
- **Chroot from a Live ISO:** Repair a broken system from a live environment
- **Manual Dual Boot with Windows:** Install PikaOS alongside Windows
- **Niri Guide:** Configure the Niri compositor
- **Noctalia Shell (Niri):** Noctalia shell setup for Niri
- **Niri Otter Shell:** Otter-Shell setup for Niri
- **Hyprland Guide:** Configure the Hyprland compositor and keybindings
- **Noctalia Shell (Hyprland):** Noctalia shell setup for Hyprland
- **Hyprland Otter Shell:** Otter-Shell setup for Hyprland
- **Winboat Podman (Recommended):** Run Windows applications in containers
- **Winboat Docker:** Run Windows applications in containers with Docker
- **CUPS Printers:** Printer and scanner support
- **DualSense Controller Fix:** Stop the DualSense touchpad acting as a mouse
- **Snapper + Btrfs:** Automatic snapshots and boot-entry rollback
- **3rd-Party Debian Repositories:** Safely add external repositories with valid codenames

### 🛠️ Troubleshooting

Start with the common steps page — it covers terminal access, boot failures and bluescreens, greeter issues, keyboard problems, legacy NVIDIA cards, and supergfxctl/rEFInd recovery.

- **Common Troubleshooting Steps:** Fixes for failed updates, broken display managers, keyboard problems, and graphical lockouts
- **Blender Title Bars:** Wayland title bar fix for GNOME
- **Booster SCSI LUKS Crash:** Boot failure workaround
- **GTK3 Themes Don't Stick:** Theme persistence fix
- **KWin Freezing (AMD RA24):** Wayland compositor freeze fix
- **LACT Stuttering:** Fan control stutter fix
- **NVIDIA GTK/GSK Crash:** Application crash fix
- **Suspend/Wake Fix:** Resume-from-sleep issues

### ⚙️ Advanced & Internals

- **What PikaOS Changes from Debian:** System modifications overview
- **Default Configuration:** Default system settings reference
- **Bootloader & Initramfs:** Technical bootloader and initramfs details
- **Additions to Debian:** Additional packages, tools, and repositories

### 🤝 Contributing & Community

- **Getting Involved:** All ways to participate: development, design, docs, community
- **Documentation Guidelines:** Writing standards for wiki contributors
- **Translate with Weblate:** Localize PikaOS
- **Feedback & Support:** Report issues and suggest improvements

---

## Support

- **Website & downloads:** [pika-os.com](https://pika-os.com)
- **Discord community:** [discord.gg/Ky4tUXkMZE](https://discord.gg/Ky4tUXkMZE)
- **Source code & packages:** [git.pika-os.com](https://git.pika-os.com)
- **Report a wiki problem:** [Feedback & Support](/getting-involved/feedback)
