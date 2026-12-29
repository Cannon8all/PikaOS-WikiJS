---
title: "Preview 1: Card grid"
description: "Card grid layout for the wiki index."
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

<div style="display:flex; flex-wrap:wrap; gap:12px;">
  <a href="https://pika-os.com/#editions" style="flex:1 1 240px; display:block; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31; text-decoration:none; color:#e8eaed;">
    <div style="font-weight:700; margin:6px 0 4px;">Full ISO</div>
    <div style="font-size:13px; color:#9aa4b0;">Browsers, office suite, gaming apps, and NVIDIA drivers included</div>
    <div style="font-size:12px; color:#ffde34; margin-top:8px;">Download →</div>
  </a>
  <a href="https://pika-os.com/#editions" style="flex:1 1 240px; display:block; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31; text-decoration:none; color:#e8eaed;">
    <div style="font-weight:700; margin:6px 0 4px;">Minimal ISO</div>
    <div style="font-size:13px; color:#9aa4b0;">Bare base system; desktops and apps are downloaded during install</div>
    <div style="font-size:12px; color:#ffde34; margin-top:8px;">Download →</div>
  </a>
</div>

The iso detects your GPU and picks the driver, and older NVIDIA cards get the 580 driver with the LTS kernel. See [Which ISO to Download](/getting-started/which-iso) and the [Editions Guide](/getting-started/editions) to choose.

---

## Documentation

<div style="display:flex; flex-wrap:wrap; gap:12px;">
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🚀</div>
    <div style="font-weight:700; margin:6px 0 4px;">Getting Started (4 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/getting-started/intro"><strong>Introduction</strong></a>: What PikaOS is, core specifications, and quick-start checklist</li>
      <li style="margin-bottom:4px;"><a href="/getting-started/editions"><strong>Editions Guide</strong></a>: Choose Zoolander, GNOME, KDE, Hyprland, Niri, or COSMIC</li>
      <li style="margin-bottom:4px;"><a href="/getting-started/which-iso"><strong>Which ISO to Download</strong></a>: Full vs minimal ISO, and which desktops the installer offers</li>
      <li style="margin-bottom:4px;"><a href="/getting-started/bios-checklist"><strong>BIOS Checklist</strong></a>: Prepare firmware before install: Secure Boot, CSM, SATA mode</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">💿</div>
    <div style="font-weight:700; margin:6px 0 4px;">Installation (6 pages)</div>
    <div style="font-size:12px; color:#9aa4b0; margin-bottom:6px;">Read in order: overview → prepare USB → install → post-install.</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/installation/overview"><strong>Installation Overview</strong></a>: What you need before installing, phase-by-phase summary</li>
      <li style="margin-bottom:4px;"><a href="/installation/prepare-usb"><strong>Prepare USB</strong></a>: Verify checksum, write ISO to USB</li>
      <li style="margin-bottom:4px;"><a href="/installation/boot-settings"><strong>Boot settings</strong></a>: Boot from the USB into the installer</li>
      <li style="margin-bottom:4px;"><a href="/installation/verify-iso"><strong>Verify the PikaOS ISO</strong></a>: Check the download's MD5/SHA-256 checksum before writing it to USB</li>
      <li style="margin-bottom:4px;"><a href="/installation/guided-installation"><strong>Guided Installation</strong></a>: Step-by-step automated partitioning and install</li>
      <li style="margin-bottom:4px;"><a href="/installation/post-install"><strong>Post-Install Setup</strong></a>: First steps after installation: updates, repositories, wizard</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🧰</div>
    <div style="font-weight:700; margin:6px 0 4px;">System Basics (7 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/system-basics/pikman-cli"><strong>Pikman CLI</strong></a>: Command-line package management (APT + Flatpak)</li>
      <li style="margin-bottom:4px;"><a href="/system-basics/pikman-gui"><strong>Pikman GUI</strong></a>: Graphical software and update manager</li>
      <li style="margin-bottom:4px;"><a href="/system-basics/repositories"><strong>Repositories</strong></a>: Configure package sources: Nest, Raven/Pigeon, Parrot, Cockatiel</li>
      <li style="margin-bottom:4px;"><a href="/system-basics/pika-welcome"><strong>PikaOS Welcome App</strong></a>: First-boot configuration assistant</li>
      <li style="margin-bottom:4px;"><a href="/system-basics/kernel-manager"><strong>Kernel Manager</strong></a>: Switch kernel versions and SCX schedulers</li>
      <li style="margin-bottom:4px;"><a href="/system-basics/pika-paste"><strong>PikaPaste</strong></a>: Securely share logs and command output</li>
      <li style="margin-bottom:4px;"><a href="/system-basics/pikaos-device-manager"><strong>Device Manager</strong></a>: Hardware detection and one-click driver management</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🖥️</div>
    <div style="font-weight:700; margin:6px 0 4px;">Hardware & Drivers (3 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/hardware-and-drivers/nvidia-drivers"><strong>NVIDIA Drivers</strong></a>: Install and configure NVIDIA graphics</li>
      <li style="margin-bottom:4px;"><a href="/hardware-and-drivers/intel-amd-drivers"><strong>Intel/AMD Drivers</strong></a>: Open-source driver setup and profiles</li>
      <li style="margin-bottom:4px;"><a href="/hardware-and-drivers/nvidia-580-legacy-setup"><strong>NVIDIA 580 Legacy Setup</strong></a>: Legacy GPU support (GTX 580 and similar)</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🎮</div>
    <div style="font-weight:700; margin:6px 0 4px;">Gaming (6 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/gaming/gaming-on-pikaos"><strong>Gaming on PikaOS</strong></a>: Complete gaming overview: Proton versions, launch commands, Gamescope</li>
      <li style="margin-bottom:4px;"><a href="/gaming/anti-cheat"><strong>Anti-Cheat (EAC v2): Fortnite and Other EAC Games</strong></a>: Play Fortnite and other EAC games</li>
      <li style="margin-bottom:4px;"><a href="/gaming/falcond"><strong>falcond</strong></a>: Automatic game optimization daemon with per-game profiles</li>
      <li style="margin-bottom:4px;"><a href="/gaming/falcon-gamemode"><strong>Falcon Gamemode</strong></a>: Manual performance optimization utility</li>
      <li style="margin-bottom:4px;"><a href="/gaming/nvidia-dlss-switcher"><strong>NVIDIA DLSS Switcher</strong></a>: Update and toggle DLSS versions per game</li>
      <li style="margin-bottom:4px;"><a href="/gaming/amd-fsr4-switcher"><strong>AMD FSR4 Switcher</strong></a>: Enable FSR4 upscaling on AMD GPUs</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🎨</div>
    <div style="font-weight:700; margin:6px 0 4px;">Customization (2 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/customization/gnome-layouts"><strong>GNOME Layouts</strong></a>: Switch between Windows, macOS, Unity, and GNOME layouts</li>
      <li style="margin-bottom:4px;"><a href="/customization/otter-layouts"><strong>Otter Layouts</strong></a>: Switch between Otter, Classic, Eleven, GNOME 2, PineApple, Unity, and Vertical layouts</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🧭</div>
    <div style="font-weight:700; margin:6px 0 4px;">Guides (16 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/guides/secure-boot"><strong>Secure Boot</strong></a>: Enable Secure Boot with MOK enrollment</li>
      <li style="margin-bottom:4px;"><a href="/guides/automount-disks"><strong>Automount Disks</strong></a>: Configure persistent automatic disk mounting</li>
      <li style="margin-bottom:4px;"><a href="/guides/chrooting-from-a-live-iso"><strong>Chroot from a Live ISO</strong></a>: Repair a broken system from a live environment</li>
      <li style="margin-bottom:4px;"><a href="/guides/manual-dual-boot-with-windows"><strong>Manual Dual Boot with Windows</strong></a>: Install PikaOS alongside Windows</li>
      <li style="margin-bottom:4px;"><a href="/guides/niri-guide"><strong>Niri Guide</strong></a>: Configure the Niri compositor</li>
      <li style="margin-bottom:4px;"><a href="/guides/noctalia-niri"><strong>Noctalia Shell (Niri)</strong></a>: Noctalia shell setup for Niri</li>
      <li style="margin-bottom:4px;"><a href="/guides/otter-shell-niri"><strong>Niri Otter Shell</strong></a>: Otter-Shell setup for Niri</li>
      <li style="margin-bottom:4px;"><a href="/guides/hyprland-guide"><strong>Hyprland Guide</strong></a>: Configure the Hyprland compositor and keybindings</li>
      <li style="margin-bottom:4px;"><a href="/guides/noctalia-hyprland"><strong>Noctalia Shell (Hyprland)</strong></a>: Noctalia shell setup for Hyprland</li>
      <li style="margin-bottom:4px;"><a href="/guides/otter-shell-hyprland"><strong>Hyprland Otter Shell</strong></a>: Otter-Shell setup for Hyprland</li>
      <li style="margin-bottom:4px;"><a href="/guides/winboat"><strong>Winboat Podman (Recommended)</strong></a>: Run Windows applications in containers</li>
      <li style="margin-bottom:4px;"><a href="/guides/winboat-docker"><strong>Winboat Docker</strong></a>: Run Windows applications in containers with Docker</li>
      <li style="margin-bottom:4px;"><a href="/guides/cups-printers"><strong>CUPS Printers</strong></a>: Printer and scanner support</li>
      <li style="margin-bottom:4px;"><a href="/guides/dualsense-controller-fix"><strong>DualSense Controller Fix</strong></a>: Stop the DualSense touchpad acting as a mouse</li>
      <li style="margin-bottom:4px;"><a href="/guides/snapper-btrfs"><strong>Snapper + Btrfs</strong></a>: Automatic snapshots and boot-entry rollback</li>
      <li style="margin-bottom:4px;"><a href="/guides/3rd-party-debian-repos"><strong>3rd-Party Debian Repositories</strong></a>: Safely add external repositories with valid codenames</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🛠️</div>
    <div style="font-weight:700; margin:6px 0 4px;">Troubleshooting (8 pages)</div>
    <div style="font-size:12px; color:#9aa4b0; margin-bottom:6px;">Start with the common steps page — it covers terminal access, boot failures and bluescreens, greeter issues, keyboard problems, legacy NVIDIA cards, and supergfxctl/rEFInd recovery.</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/common-faults/common-troubleshooting-steps"><strong>Common Troubleshooting Steps</strong></a>: Fixes for failed updates, broken display managers, keyboard problems, and graphical lockouts</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/blender-title-bars"><strong>Blender Title Bars</strong></a>: Wayland title bar fix for GNOME</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/booster-scsi-luks-crash"><strong>Booster SCSI LUKS Crash</strong></a>: Boot failure workaround</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/gtk3-themes-dont-stick"><strong>GTK3 Themes Don't Stick</strong></a>: Theme persistence fix</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/kwin-ra24-freezing"><strong>KWin Freezing (AMD RA24)</strong></a>: Wayland compositor freeze fix</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/lact-stuttering"><strong>LACT Stuttering</strong></a>: Fan control stutter fix</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/nvidia-gtk-gsk-crash"><strong>NVIDIA GTK/GSK Crash</strong></a>: Application crash fix</li>
      <li style="margin-bottom:4px;"><a href="/common-faults/suspend-wake-fix"><strong>Suspend/Wake Fix</strong></a>: Resume-from-sleep issues</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">⚙️</div>
    <div style="font-weight:700; margin:6px 0 4px;">Advanced & Internals (4 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/advanced-and-internals/what-pikaos-changes-from-debian"><strong>What PikaOS Changes from Debian</strong></a>: System modifications overview</li>
      <li style="margin-bottom:4px;"><a href="/advanced-and-internals/default-configuration"><strong>Default Configuration</strong></a>: Default system settings reference</li>
      <li style="margin-bottom:4px;"><a href="/advanced-and-internals/bootloader-and-initramfs"><strong>Bootloader & Initramfs</strong></a>: Technical bootloader and initramfs details</li>
      <li style="margin-bottom:4px;"><a href="/advanced-and-internals/additions"><strong>Additions to Debian</strong></a>: Additional packages, tools, and repositories</li>
    </ul>
  </div>
  <div style="flex:1 1 300px; padding:16px; border:1px solid #3a4049; border-radius:10px; background:#262a31;">
    <div style="font-size:24px;">🤝</div>
    <div style="font-weight:700; margin:6px 0 4px;">Contributing & Community (4 pages)</div>
    <ul style="margin:0; padding-left:18px; font-size:13px;">
      <li style="margin-bottom:4px;"><a href="/getting-involved/overview"><strong>Getting Involved</strong></a>: All ways to participate: development, design, docs, community</li>
      <li style="margin-bottom:4px;"><a href="/getting-involved/documentation-guidelines"><strong>Documentation Guidelines</strong></a>: Writing standards for wiki contributors</li>
      <li style="margin-bottom:4px;"><a href="/getting-involved/translate-weblate"><strong>Translate with Weblate</strong></a>: Localize PikaOS</li>
      <li style="margin-bottom:4px;"><a href="/getting-involved/feedback"><strong>Feedback & Support</strong></a>: Report issues and suggest improvements</li>
    </ul>
  </div>
</div>
---

## Support

- **Website & downloads:** [pika-os.com](https://pika-os.com)
- **Discord community:** [discord.gg/Ky4tUXkMZE](https://discord.gg/Ky4tUXkMZE)
- **Source code & packages:** [git.pika-os.com](https://git.pika-os.com)
- **Report a wiki problem:** [Feedback & Support](/getting-involved/feedback)
