# PikaOS Documentation {#pikaos-documentation}

**PikaOS is a rolling-release Linux distribution built on Debian Sid, optimized for gaming, content creation, and daily use.** It ships an x86-64-v3/O3/LTO-optimized package repository, a custom performance kernel with CachyOS patches and switchable SCX schedulers, and a self-maintained graphics stack (latest Mesa, NVIDIA, ROCm, CUDA, OneAPI) so Windows games run out of the box.

New to PikaOS? Start with the [Introduction](/01-getting-started/01-intro), then follow the [Installation](#installation) section in order. Every page below is listed exactly once, grouped by topic.

---

## Get PikaOS {#get-pikaos}

Download the edition and GPU variant that matches your hardware. Each edition comes in a **Standard** (open-source AMD/Intel drivers) and **NVIDIA** (proprietary drivers pre-configured) ISO. See the [Editions Guide](/01-getting-started/02-editions) to choose.

| Edition | Download Link | 
|---------|--------------|
| **GNOME** | [Download](https://pika-os.com/#editions) | 
| **KDE Plasma** | [Download](https://pika-os.com/#editions) 
| **Hyprland** | [Download](https://pika-os.com/#editions) | 
| **Niri** | [Download](https://pika-os.com/#editions) | 
| **COSMIC** | [Download](https://pika-os.com/#editions) | 

Older NVIDIA GPU (GTX 10 / 900 / 750 Ti)? See the [NVIDIA 580 Legacy Driver Setup](/04-hardware-and-drivers/03-nvidia-580-legacy-setup) for the special driver package.

---

## Documentation {#documentation}

### Getting Started {#getting-started}

| Document | Description |
|----------|-------------|
| [Introduction](/01-getting-started/01-intro) | What PikaOS is, core specifications, and quick-start checklist |
| [Editions Guide](/01-getting-started/02-editions) | Choose GNOME, KDE, Hyprland, Niri, or COSMIC |
| [BIOS Checklist](/01-getting-started/03-bios-checklist) | Prepare firmware before install: Secure Boot, CSM, SATA mode |

### Installation {#installation}

Read in order: overview → prepare USB → install → post-install.

| Document | Description |
|----------|-------------|
| [Installation Overview](/02-installation/01-overview) | What you need before installing, phase-by-phase summary |
| [Preparing USB and Booting](/02-installation/02-prepare-usb-and-boot) | Verify checksum, write ISO to USB, boot the installer |
| [Guided Installation](/02-installation/03-guided-install) | Step-by-step automated partitioning and install |
| [Post-Install Setup](/02-installation/04-post-install) | First steps after installation: updates, repositories, wizard |
| [Dual Boot Windows](/02-installation/05-dual-boot-windows) | Install PikaOS alongside Windows |

### System Basics {#system-basics}

| Document | Description |
|----------|-------------|
| [Pikman CLI](/03-system-basics/01-pikman-cli) | Command-line package management (APT + Flatpak) |
| [Pikman GUI](/03-system-basics/02-pikman-gui) | Graphical software and update manager |
| [Repositories](/03-system-basics/03-repositories) | Configure package sources: Nest, Raven/Pigeon, Parrot, Cockatiel |
| [PikaOS Welcome App](/03-system-basics/04-pika-welcome) | First-boot configuration assistant |
| [Kernel Manager](/03-system-basics/05-kernel-manager) | Switch kernel versions and SCX schedulers |
| [PikaPaste](/03-system-basics/06-pika-paste) | Securely share logs and command output |
| [Device Manager](/03-system-basics/07-pikaos-device-manager) | Hardware detection and one-click driver management |

### Hardware & Drivers {#hardware--drivers}

| Document | Description |
|----------|-------------|
| [NVIDIA Drivers](/04-hardware-and-drivers/01-nvidia-drivers) | Install and configure NVIDIA graphics |
| [Intel/AMD Drivers](/04-hardware-and-drivers/02-intel-amd-drivers) | Open-source driver setup and profiles |
| [NVIDIA 580 Legacy Setup](/04-hardware-and-drivers/03-nvidia-580-legacy-setup) | Legacy GPU support (GTX 580 and similar) |

### Gaming {#gaming}

| Document | Description |
|----------|-------------|
| [Gaming on PikaOS](/05-gaming/01-gaming-on-pikaos) | Complete gaming overview: Proton versions, launch commands, Gamescope |
| [falcond](/05-gaming/02-falcond) | Automatic game optimization daemon with per-game profiles |
| [Falcon Gamemode](/05-gaming/03-falcon-gamemode) | Manual performance optimization utility |
| [NVIDIA DLSS Switcher](/05-gaming/04-nvidia-dlss-switcher) | Update and toggle DLSS versions per game |
| [AMD FSR4 Switcher](/05-gaming/05-amd-fsr4-switcher) | Enable FSR4 upscaling on AMD GPUs |

### Customization {#customization}

| Document | Description |
|----------|-------------|
| [GNOME Layouts](/06-customization/01-gnome-layouts) | Switch between Windows, macOS, Unity, and GNOME layouts |

### Guides {#guides}

| Document | Description |
|----------|-------------|
| [3rd-Party Debian Repositories](/07-guides/01-3rd-party-debian-repos) | Safely add external repositories with valid codenames |
| [Automount Disks](/07-guides/02-automount-disks) | Configure persistent automatic disk mounting |
| [CUPS Printers](/07-guides/03-cups-printers) | Printer and scanner support |
| [Secure Boot](/07-guides/04-secure-boot) | Enable Secure Boot with MOK enrollment |
| [Snapper + Btrfs](/07-guides/05-snapper-btrfs) | Automatic snapshots and boot-entry rollback |
| [Chroot from a Live ISO](/07-guides/06-chrooting-from-a-live-iso) | Repair a broken system from a live environment |
| [Winboat](/07-guides/07-winboat) | Run Windows applications in containers |
| [Hyprland Guide](/07-guides/08-hyprland-guide) | Configure the Hyprland compositor and keybindings |
| [Noctalia Shell (Hyprland)](/07-guides/09-noctalia-hyprland) | Noctalia shell setup for Hyprland |
| [Otter-Shell (Hyprland)](/07-guides/10-otter-shell-hyprland) | Otter-Shell setup for Hyprland |
| [Niri Guide](/07-guides/11-niri-guide) | Configure the Niri compositor |
| [Noctalia Shell (Niri)](/07-guides/12-noctalia-niri) | Noctalia shell setup for Niri |
| [Otter-Shell (Niri)](/07-guides/13-otter-shell-niri) | Otter-Shell setup for Niri |
| [DualSense Controller Fix](/07-guides/14-dualsense-controller-fix) | Stop the DualSense touchpad acting as a mouse |

### Troubleshooting {#troubleshooting}

Start with the common steps page — it covers terminal access, boot failures and bluescreens, greeter issues, keyboard problems, legacy NVIDIA cards, and supergfxctl/rEFInd recovery.

| Document | Description |
|----------|-------------|
| [Common Troubleshooting Steps](/08-common-faults/01-common-troubleshooting-steps) | Fixes for failed updates, broken display managers, keyboard problems, and graphical lockouts |
| [Blender Title Bars](/08-common-faults/02-blender-title-bars) | Wayland title bar fix for GNOME |
| [Booster SCSI LUKS Crash](/08-common-faults/03-booster-scsi-luks-crash) | Boot failure workaround |
| [GTK3 Themes Don't Stick](/08-common-faults/04-gtk3-themes-dont-stick) | Theme persistence fix |
| [KWin Freezing (AMD RA24)](/08-common-faults/05-kwin-ra24-freezing) | Wayland compositor freeze fix |
| [LACT Stuttering](/08-common-faults/06-lact-stuttering) | Fan control stutter fix |
| [NVIDIA GTK/GSK Crash](/08-common-faults/07-nvidia-gtk-gsk-crash) | Application crash fix |
| [Suspend/Wake Fix](/08-common-faults/08-suspend-wake-fix) | Resume-from-sleep issues |

### Advanced & Internals {#advanced--internals}

| Document | Description |
|----------|-------------|
| [What PikaOS Changes from Debian](/09-advanced-and-internals/01-what-pikaos-changes-from-debian) | System modifications overview |
| [Default Configuration](/09-advanced-and-internals/02-default-configuration) | Default system settings reference |
| [Bootloader & Initramfs](/09-advanced-and-internals/03-bootloader-and-initramfs) | Technical bootloader and initramfs details |
| [Additions to Debian](/09-advanced-and-internals/04-additions) | Additional packages, tools, and repositories |

### Contributing & Community {#contributing--community}

| Document | Description |
|----------|-------------|
| [Getting Involved](/10-getting-involved/01-overview) | All ways to participate: development, design, docs, community |
| [Documentation Guidelines](/10-getting-involved/02-documentation-guidelines) | Writing standards for wiki contributors |
| [Translate with Weblate](/10-getting-involved/03-translate-weblate) | Localize PikaOS |
| [Feedback & Support](/10-getting-involved/04-feedback) | Report issues and suggest improvements |

---

## Support {#support}

- **Website & downloads:** [pika-os.com](https://pika-os.com)
- **Discord community:** [discord.gg/Ky4tUXkMZE](https://discord.gg/Ky4tUXkMZE)
- **Source code & packages:** [git.pika-os.com](https://git.pika-os.com)
- **Report a wiki problem:** [Feedback & Support](/10-getting-involved/04-feedback)
