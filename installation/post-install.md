# PikaOS Post-Installation Setup Guide {#pikaos-post-installation-setup-guide}

---

**Essential first steps after installing PikaOS.** This guide covers the initial boot experience, Welcome app configuration, system updates, and recommended setup procedures for a smooth start with your new system.

# First Boot Experience {#first-boot-experience}

The first boot sets the stage; a few immediate actions keep the system healthy.

## Immediate Actions After Installation {#immediate-actions-after-installation}

When installation completes and system prompts reboot:

1. **Remove USB drive** when prompted (or before reboot)
2. System begins automatic restart sequence
3. Wait for PikaOS bird logo to appear on screen
4. **Press Enter** at the bird logo to start your new system

> 💡 **Tip:** If you don't press Enter, system may attempt to boot from existing OS (if dual-booting) or show the rEFInd bootloader menu instead of starting PikaOS directly.

# Desktop Loading & Welcome Wizard {#desktop-loading--welcome-wizard}

Watch what happens while the desktop loads, then finish the welcome wizard.

## First Boot Sequence {#first-boot-sequence}

**Expected flow after pressing Enter:**

1. System loads PikaOS desktop environment
2. **First boot wizard appears automatically** — titled "Welcome to PikaOS"
3. Click **"Let's Start"** button to begin setup steps
4. Follow guided configuration process
5. System may prompt for final reboot when complete

![The first boot wizard appearing automatically](/firstboot.jpg)

![Completing the first boot setup steps](/firstbootcomplete.jpg)

> 💡 **Tip:** Take your time through the wizard — it guides you through essential configuration steps tailored to your system and preferences.

## First Setup Wizard Steps {#first-setup-wizard-steps}

The "PikaOS First Setup" wizard walks you through eight steps. The screens below show what to expect on each one.

## Step 1: Welcome {#step-1-welcome}

The wizard opens on the "Welcome to PikaOS" overview with the remaining tasks listed. Open the next step to continue, or skip for now and come back later — the same settings stay available in the Welcome app (Pika Hub), so nothing is lost by deferring.

![The PikaOS welcome wizard overview, step 1 of 8](/post-install-images/post-install-welcome.png)

## Step 2: Internet {#step-2-internet}

Your network connection is active; you can check for updates in the next steps, or continue without a connection and update later. If you defer, run `pikman upgrade` soon after first boot — a fresh install should get its security patches and current kernel immediately.

![The PikaOS First Setup Internet step, step 2 of 8](/post-install-images/post-install-internet.png)

## Step 3: Create your account {#step-3-create-your-account}

Choose the name and password you will use to sign in and approve system changes; the hostname defaults to `pikaos`.

![The PikaOS First Setup Create your account step, step 3 of 8](/post-install-images/post-install-account.png)

## Step 4: System Updates {#step-4-system-updates}

Review available updates and install them here, or continue and update later. Updating now installs the latest security patches, updates all installed applications, ensures the kernel is current, and fixes any installation-time issues.

> ⚠️ **Warning:** Always update promptly after installation — outdated packages may have known vulnerabilities. You can also update later with `pikman upgrade`, or from the Welcome app, which lists System Updates as a critical task.

![The PikaOS First Setup System Updates step, step 4 of 8](/post-install-images/post-install-updates.png)

## Step 5: Drivers for your hardware {#step-5-drivers-for-your-hardware}

Install drivers for your graphics card and other devices; pick from the compatible driver packages, and check for updates to refresh the list. Changing graphics drivers may require a reboot, because proprietary NVIDIA/AMD drivers need to be reloaded — see [NVIDIA Drivers Setup](/hardware-and-drivers/nvidia-drivers) for full configuration.

![The PikaOS First Setup Drivers step, step 5 of 8](/post-install-images/post-install-drivers.png)

## Step 6: Media codecs {#step-6-media-codecs}

Install additional video playback and encoding packages; if everything is already installed, the page says so. The codecs complement the media apps you can add later in the Welcome app (VLC, MPV, Audacity).

![The PikaOS First Setup Media codecs step, step 6 of 8](/post-install-images/post-install-codecs.png)

## Step 7: Ready for gaming {#step-7-ready-for-gaming}

Add PikaOS gaming tools, launchers, and compatibility packages. Once setup is done, see the [Gaming Guide](/gaming/gaming-on-pikaos) and [Falcond](/gaming/falcond) to choose the right Proton version for your games.

![The PikaOS First Setup Ready for gaming step, step 7 of 8](/post-install-images/post-install-gaming.png)

## Step 8: You're all set {#step-8-youre-all-set}

Restart to finish setup. The wizard may instruct a reboot if the kernel was updated, graphics drivers changed, or system configuration was modified — final setup steps require a fresh session. After the reboot you can manage drivers and optional software later in the Welcome app.

![The PikaOS First Setup You're all set step, step 8 of 8](/post-install-images/post-install-finish.png)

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

# Essential First Steps Checklist {#essential-first-steps-checklist}

Knock these out in order of priority after your first boot.

## Priority 1: System Updates (Critical) {#priority-1-system-updates-critical}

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

## Priority 2: Install Recommended Applications {#priority-2-install-recommended-applications}

**Use the Welcome app to install common applications:**

| Category | Suggested Apps | Purpose |
| :--- | :---: | :--- |
| **Productivity** | LibreOffice, GIMP, Inkscape | Office suite and graphics editing |
| **Media** | VLC, MPV, Audacity | Video/audio playback and editing |
| **Development** | VS Code, Git, Terminal tools | Software development environment |
| **Utilities** | Timeshift, Disk Usage Analyzer | System backup and monitoring |

> 💡 **Tip:** The Welcome app provides curated recommendations based on your desktop environment. Review suggestions before installing to avoid unnecessary bloat.

# Final Reboot After Setup {#final-reboot-after-setup}

A final reboot applies everything configured during setup.

## When to Reboot {#when-to-reboot}

The Welcome wizard may instruct you to reboot in these scenarios:

| Scenario | Reason for Reboot |
| :--- | :--- |
| **Kernel updated** | New kernel requires restart to load |
| **Graphics drivers changed** | Proprietary NVIDIA/AMD drivers need reload |
| **System configuration modified** | Core settings changes take effect |
| **Welcome wizard complete** | Final setup steps require fresh session |

# What's Next: Exploring PikaOS {#whats-next-exploring-pikaos}

Once setup is done, these pages make good next reads.

## Recommended Learning Path {#recommended-learning-path}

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

# Congratulations! {#congratulations}

You've successfully completed the initial PikaOS setup. Your system is now ready for regular use with:

- ✅ Latest updates and security patches installed
- ✅ Properly configured desktop environment
- ✅ Essential applications available
- ✅ Foundation for advanced customization laid

**Next steps:** Explore the [Gaming Guide](/gaming/gaming-on-pikaos) if you want to start playing games, or dive into [System Basics](/system-basics/pikman-cli) to master PikaOS tools and commands.
