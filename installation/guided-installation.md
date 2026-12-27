# Guided Installation {#guided-installation}

**Complete walkthrough of the PikaOS installer, step by step.** From the first Welcome screen to the final review, this guide covers every page of the installer: partitioning, Secure Boot, swap, the rEFInd boot menu, your desktop choice, layout and software selection.

> ⚠️ **BACKUP WARNING:** Before installing, it is your responsibility to back up all data. The installation erases all data on the selected drives and cannot be undone.
>
> **Ensure you have backed up any important files before proceeding.** Data loss during installation is permanent and irreversible.

# Step 1: Welcome {#step-1-welcome}

The installer opens on the Welcome screen: "Install PikaOS, or explore the live desktop first."

- **Try live session** — boot into a full PikaOS desktop from the USB without touching your disks. Use this first if you want to check Wi-Fi, graphics or hardware compatibility.
- **Begin installation** — start the guided installer right away.

Either way you continue through the same pages; the live session is only a detour. The sidebar lists the whole flow — Welcome, Language, Keyboard, Time zone, Destination, Desktop, Layout, Software, Review, Install — and you create your account only after the first restart, so nothing you pick here writes personal data to disk.

![The PikaOS Installer Welcome screen with the Try live session and Begin installation buttons](/installer-images/installer-welcome.png)

# Step 2: Language {#step-2-language}

Pick your language and region. This sets the installer's interface language, the keyboard conventions used in later steps, and the system locale for your installed system.

# Step 3: Keyboard {#step-3-keyboard}

Select your physical keyboard layout and variant (for example `English (US)`, or a layout such as `Belgian (comma)` or `German`). The installer usually detects the layout automatically — verify it matches your physical keyboard, and test it in the provided test field if offered. Getting this right here matters: everything you type later, including passwords, uses this layout.

# Step 4: Timezone {#step-4-timezone}

Search for a nearby city to set your local time. Searching by city is more reliable than picking a region — the result is your UTC offset and whether daylight saving applies.

# Step 5: Destination {#step-5-destination}

This is the most important page of the installer: it decides what gets written to which disk. Take your time here.

## Partitioning Mode {#partitioning-mode}

Choose how the installer lays out the disk:

| Option | Description | Best For |
| :--- | :--- | :--- |
| **Erase disk** | Wipes the selected drive and installs PikaOS on it, with optional advanced settings | Most users, fresh installs and single-boot systems |
| **Install alongside** | Shrinks an existing system (typically Windows) and installs PikaOS in the free space, keeping both | Dual-boot users who want a guided split |
| **Manual partitioning** | Manual control over every partition and mount point | Advanced users, custom configurations |

> 💡 **Tip:** For a typical installation select **Erase disk** — the top option. It provides the best balance of automation and customization. Installing next to Windows by hand instead? Follow the [Manual Dual Boot with Windows](/guides/manual-dual-boot-with-windows) guide.

Pick the target disk in the **Choose an option** dropdown (hit **Refresh** if the list looks stale). The disk list shows device, type (NVMe/SATA SSD/HDD), capacity and used space.

![The PikaOS Installer Destination page showing Erase disk, Install alongside and Manual partitioning, the root filesystem choice, Set up Secure Boot and Advanced options](/installer-images/installer-destination.png)

With a disk selected, the installer lists what is currently on it — partitions, sizes and filesystems — so you can double-check the target before it is overwritten.

![The Destination page with /dev/vda selected, showing its existing EFI, PikaOS and PikaRoot partitions](/installer-images/installer-destination-selected.png)

> ⚠️ **Warning:** Double-check you've selected the correct drive! Installing to the wrong disk will erase all data on that device permanently.

## Root Filesystem {#root-filesystem}

Pick the filesystem for the root partition. XFS is selected by default.

| Filesystem | Default | Features | Best For |
| :--- | :---: | :--- | :--- |
| **XFS** | ✅ Selected | High-performance for large files, mature and stable | Performance-focused desktops, media workloads |
| **EXT4** | ❌ | Traditional, stable, widely supported | Maximum compatibility, simplicity |
| **BTRFS** | ❌ | Copy-on-write, built-in snapshots, compression | Users who want automatic backup and recovery features |

## Set Up Secure Boot {#set-up-secure-boot}

Tick **Set up Secure Boot** on the Destination page to enroll the PikaOS Secure Boot key during installation.

- Type a **one-time password** twice. It is used only on the blue MOK Manager screen after the first reboot — something simple is fine.
- The password must only use characters from a **US keyboard layout**, since that is all the MOK Manager screen understands.
- Optionally tick **Start in anti-cheat mode by default** if you want the system to boot into the anti-cheat lockdown entry every time — see [Anti-Cheat (EAC v2)](/gaming/anti-cheat) for what that mode does.

The full Secure Boot flow, including what happens on the MOK Manager screen after reboot, is covered in the [Secure Boot guide](/guides/secure-boot).

![The Set up Secure Boot checkbox with its password fields and the Start in anti-cheat mode by default option](/installer-images/installer-secure-boot.png)

## Home Directory {#home-directory}

Choose whether your home directory lives on the same filesystem as the system or on its own partition:

- **Same filesystem** (default) — root and `/home` share one partition; the simplest option and the right pick for most users
- **Separate partition** — `/home` gets its own partition, keeping user data apart from the system files

Tick **Encrypt root and /home with LUKS** if you want full-disk encryption for root and home.

## Advanced Options {#advanced-options}

Click **"Advanced Options"** to fine-tune swap, the boot menu and boot compatibility before installation begins.

### Swap {#swap}

Choose how virtual memory (swap) is configured:

| Option | Default | Description | Best For |
| :--- | :---: | :--- | :--- |
| **None / zram** | ✅ Selected | Compressed RAM-based swap, no disk file | Most users, SSD longevity |
| **Half RAM** | ❌ | Swap file = half of installed RAM | Systems with less memory |
| **Equal RAM** | ❌ | Swap file = full installed RAM | Low-RAM systems, hibernation |
| **Custom** | ❌ | Manual swap size | Advanced users, specific needs |

Zram (the default) keeps swap in compressed RAM: faster than disk-based swap, no extra SSD wear, and it adapts to memory pressure automatically. Only pick a traditional swap file if you have little RAM or need hibernation — hibernation requires swap at least as large as your RAM.

> 💡 **Tip:** For most machines with 8GB RAM or more, leave **None / zram** as is.

### rEFInd Boot Menu {#refind-boot-menu}

PikaOS uses rEFInd as its bootloader. Set how the boot menu behaves:

| Option | Behavior |
| :--- | :--- |
| **Boot immediately** | No menu; the default entry boots straight away |
| **Always show** | The full rEFInd menu appears at every boot and waits for you |
| **Timed menu** | The menu appears with a countdown and auto-boots the default entry when the timeout expires |

With **Timed menu**, set the countdown using the **Boot menu timeout (seconds)** stepper (− / +). Dual-boot users usually want **Always show** so Windows stays reachable; single-boot users can pick **Boot immediately** for the fastest startup.

![The lower Destination options: Separate /home and LUKS, Swap, the rEFInd boot menu with a 20-second timeout, and BOOTX64 mode](/installer-images/installer-advanced.png)

### BOOTX64 Mode (MSI Compatibility) {#bootx64-mode-msi-compatibility}

> ⚠️ **IMPORTANT for MSI motherboards:** MSI's UEFI implementation needs this setting or the system may fail to boot after installation ("No bootable device", despite correct BIOS settings).

If you have an **MSI motherboard**, tick the **BOOTX64 mode (MSI compatibility)** checkbox in the advanced options (see the screenshot above) and continue with the installation as normal.

# Step 6: Choose Your Desktop {#step-6-choose-your-desktop}

Pick the desktop environment you install first. The installer offers two:

| Desktop | Style | Notes |
| :--- | :--- | :--- |
| **Zoolander with Otter Shell** | Tiling, scrolling or floating windows | PikaOS-native compositor; bar, launcher, notifications and settings come from Otter Shell. Panels go where you want, colors follow your wallpaper, Lua config reloads on save. |
| **KDE Plasma** | Traditional desktop | Familiar and highly adjustable, the most Windows-like option out of the box. |

Once PikaOS is installed you can add other desktop environments or window managers — **GNOME, COSMIC, Hyprland, Niri or Mango** — in the [PikaOS Welcome app](/system-basics/pika-welcome) via **Welcome → Setup → Switch desktop**. They all run on the same PikaOS base and update with the rest of the system; the old desktop stays installed in case you want it back. The full comparison is on the [Desktop Editions](/getting-started/editions) page.

> 💡 **Tip:** New to Linux? Start with one of these two. The tiling options offer the most customization but have a steeper learning curve.

![The Choose your desktop page with the Zoolander and KDE Plasma cards](/installer-images/installer-desktop.png)

# Step 7: Choose Your Layout {#step-7-choose-your-layout}

Pick where your panels sit and how new windows are arranged. The installer lists the layouts under **Panels** — Otter (default), Classic, Eleven, GNOME 2, PineApple, Unity and Vertical — the same set as the [Otter Layouts](/customization/otter-layouts) page, so you choose a complete interface style (top bar, bottom taskbar, dock on one side, and so on) instead of configuring panels by hand.

You can change both later — in the layout picker or in the **Zoolander Settings** menu.

The change takes effect straight away — no logout or restart required.

![The Choose your layout page with the Panels section: Otter, Classic, Eleven, GNOME 2, PineApple, Unity and Vertical](/installer-images/installer-layout.png)

Below the panels, the **Windows** section chooses how new windows are arranged: Dwindle (default), Master, Grid, Monocle, Spiral, Scrolling, Floating, Canvas, Side Shelves, Islands, Lanes, Accordion, Workbench, Pairs and Anchors. Each pick shows a one-line behaviour note — Dwindle, for instance, splits the focused tile in two for every new window.

![The Windows section of the layout page: Dwindle, Master, Grid, Monocle, Spiral, Scrolling, Floating, Canvas, Side Shelves, Islands, Lanes, Accordion, Workbench, Pairs and Anchors](/installer-images/installer-layout-windows.png)

# Step 8: Choose Your Software {#step-8-choose-your-software}

Pick the software you want installed alongside the system:

- **Web browser** — pick **Chromium** (default), **Firefox**, or **Skip for now** if you would rather install a browser yourself later.
- **Optional software** — toggle the ready-made stacks you want: **Gaming** (launchers, Wine and gaming tools) and **Office** (documents, spreadsheets and presentations).

Everything chosen here is installed during the setup phase. You can add or remove anything later from the [Welcome app](/system-basics/pika-welcome) or the terminal — see [Additions to Debian](/advanced-and-internals/additions) for the full list of meta packages.

![The Choose your software page with the browser choice and the Gaming and Office toggles](/installer-images/installer-software.png)

# Step 9: Review Your Installation {#step-9-review-your-installation}

The installer presents a summary of every choice — disk, language, keyboard, time zone, desktop, panels, window layout, browser, optional software, filesystem, home, encryption, swap, boot menu, BOOTX64 and Secure Boot — along with the note **Account creation: First Setup, after restarting**. The **NVIDIA** line is informational only — the GPU is detected automatically and PikaOS takes care of the driver, so there is nothing to pick here (see [NVIDIA Drivers](/hardware-and-drivers/nvidia-drivers) and [NVIDIA 580 Legacy Setup](/hardware-and-drivers/nvidia-580-legacy-setup)). Verify it before committing:

- [ ] Correct disk selected (double-check capacity and name)
- [ ] Partitioning mode matches your plan (erase disk / alongside / manual)
- [ ] Secure Boot enabled and password remembered (if chosen)
- [ ] Home directory setup as desired
- [ ] Swap, rEFInd and BOOTX64 settings match your machine
- [ ] Desktop, layout and software choices as intended

> ⚠️ **Warning:** Once you proceed, **all data on the selected drives will be erased**. There is no way back — check the summary carefully.

When everything looks right, press the red **Erase and install** button. The installer then partitions the disk, copies files and shows progress (typically a few minutes); when it finishes, the system reboots into your new installation.

![The Review your installation summary panel with the red Erase and install button](/installer-images/installer-review.png)

# What's Next {#whats-next}

- **[Post-Install Setup](/installation/post-install)** — first-boot wizard, updates and recommended setup
- **[PikaOS Welcome App](/system-basics/pika-welcome)** — switch desktops, install apps and configure the system
- **[Secure Boot guide](/guides/secure-boot)** — what happens on the MOK Manager screen after reboot