# PikaOS Post-Installation Setup Guide {#pikaos-post-installation-setup-guide}

---

**Essential first steps after installing PikaOS.** This guide covers the initial boot experience, Welcome app configuration, system updates, and recommended setup procedures for a smooth start with your new system.

---

## First Boot Experience {#first-boot-experience}

### Immediate Actions After Installation {#immediate-actions-after-installation}

When installation completes and system prompts reboot:

1. **Remove USB drive** when prompted (or before reboot)
2. System begins automatic restart sequence
3. Wait for PikaOS bird logo to appear on screen
4. **Press Enter** at the bird logo to start your new system

> 💡 **Tip:** If you don't press Enter, system may attempt to boot from existing OS (if dual-booting) or show the rEFInd bootloader menu instead of starting PikaOS directly.

---

## Desktop Loading & Welcome Wizard {#desktop-loading--welcome-wizard}

### First Boot Sequence {#first-boot-sequence}

**Expected flow after pressing Enter:**
1. System loads PikaOS desktop environment
2. **First boot wizard appears automatically** — titled "Welcome to PikaOS"
3. Click **"Let's Start"** button to begin setup steps
4. Follow guided configuration process
5. System may prompt for final reboot when complete

![The first boot wizard appearing automatically](/firstboot.jpg)

![Completing the first boot setup steps](/firstbootcomplete.jpg)

> 💡 **Tip:** Take your time through the wizard — it guides you through essential configuration steps tailored to your system and preferences.

---

## Welcome App Overview {#welcome-app-overview}

The Welcome app (Pika Hub) is PikaOS's central configuration interface, designed to help new users get started quickly while providing advanced options for experienced users.

![The PikaOS Welcome (Pika Hub) app after the final reboot](/welcome.jpg)

### What the Welcome App Helps Configure {#what-the-welcome-app-helps-configure}

| Feature | Description | Priority |
| :--- | :--- | :---: |
| **System Updates** | Check and install latest updates | Critical |
| **Repository Selection** | Choose software sources | Recommended |
| **Recommended Apps** | Install popular applications | Optional |
| **Desktop Customization** | Personalize appearance and behavior | Optional |
| **System Tools** | Access to PikaOS utilities | Optional |

> 💡 **Tip:** The Welcome app opens automatically after installation. If it doesn't appear, you can launch it from the application menu or by running `pika-welcome` in terminal.

---

## Essential First Steps Checklist {#essential-first-steps-checklist}

### Priority 1: System Updates (Critical) {#priority-1-system-updates-critical}

**Run system updates immediately after first boot:**

```bash
# Update package lists and upgrade installed packages
pikman upgrade
```

**What this does:**
- Installs latest security patches
- Updates all installed applications
- Ensures kernel is current version
- Fixes any installation-time issues

> ⚠️ **Warning:** Always update immediately after installation to ensure system stability and security. Outdated packages may have known vulnerabilities.

---

### Priority 2: Install Recommended Applications {#priority-2-install-recommended-applications}

**Use the Welcome app to install common applications:**

| Category | Suggested Apps | Purpose |
| :--- | :---: | :--- |
| **Productivity** | LibreOffice, GIMP, Inkscape | Office suite and graphics editing |
| **Media** | VLC, MPV, Audacity | Video/audio playback and editing |
| **Development** | VS Code, Git, Terminal tools | Software development environment |
| **Utilities** | Timeshift, Disk Usage Analyzer | System backup and monitoring |

> 💡 **Tip:** The Welcome app provides curated recommendations based on your desktop environment. Review suggestions before installing to avoid unnecessary bloat.

---

## Final Reboot After Setup {#final-reboot-after-setup}

### When to Reboot {#when-to-reboot}

The Welcome wizard may instruct you to reboot in these scenarios:

| Scenario | Reason for Reboot |
| :--- | :--- |
| **Kernel updated** | New kernel requires restart to load |
| **Graphics drivers changed** | Proprietary NVIDIA/AMD drivers need reload |
| **System configuration modified** | Core settings changes take effect |
| **Welcome wizard complete** | Final setup steps require fresh session |

---

## What's Next: Exploring PikaOS {#whats-next-exploring-pikaos}

### Recommended Learning Path {#recommended-learning-path}

After completing initial setup, explore these topics in order:

1. **System Basics** (Understanding Core Tools)
   * [**Pikman CLI Guide**](/system-basics/pikman-cli) — Command-line package management
   * [**Pikman GUI**](/system-basics/pikman-gui) — Graphical software manager
   * [**Repository Management**](/system-basics/repositories) — Configure software sources

2. **Hardware & Drivers** (Optimizing Your System)
   * [**NVIDIA Drivers Setup**](/hardware-and-drivers/nvidia-drivers) — Complete NVIDIA GPU configuration
   * [**Intel AMD Drivers**](/hardware-and-drivers/intel-amd-drivers) — Older hardware compatibility

3. **Gaming Setup** (If Applicable)
   * [**Gaming on PikaOS**](/gaming/gaming-on-pikaos) — Complete gaming configuration guide
   * [**Falcond**](/gaming/falcond) — Choose the right Proton version for games

---

## Related Guides {#related-guides}

* [**BIOS Checklist**](/getting-started/bios-checklist) — Configure BIOS settings before installation
* [**Prepare USB**](/installation/prepare-usb) — Write ISO to USB, verify checksum
* [**Boot settings**](/installation/boot-settings) — Configure BIOS/UEFI and boot the installer
* [**Guided Installation**](/installation/guided-install) — Automated partitioning with advanced filesystem options
* [**Manual Dual Boot with Windows**](/guides/manual-dual-boot-with-windows) — Safe Windows coexistence configuration and setup
* [**Pikman CLI Guide**](/system-basics/pikman-cli) — Command-line package management
* [**Kernel Manager**](/system-basics/kernel-manager) — Update and manage kernel versions
* [**Automount Disks**](/guides/automount-disks) — Mount extra drives automatically
* [**CUPS Printer Stack**](/guides/cups-printers) — Install and configure printers
* [**Secure Boot Setup**](/guides/secure-boot) — Enable Secure Boot for enhanced security (optional)
* [**Common Troubleshooting Steps**](/common-faults/common-troubleshooting-steps) — Comprehensive troubleshooting guide

---

## Congratulations! {#congratulations}

You've successfully completed the initial PikaOS setup. Your system is now ready for regular use with:
- ✅ Latest updates and security patches installed
- ✅ Properly configured desktop environment
- ✅ Essential applications available
- ✅ Foundation for advanced customization laid

**Next steps:** Explore the [Gaming Guide](/gaming/gaming-on-pikaos) if you want to start playing games, or dive into [System Basics](/system-basics/pikman-cli) to master PikaOS tools and commands.
