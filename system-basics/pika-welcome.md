# PikaOS Welcome {#pikaos-welcome}

---

> 💡 **PikaOS Welcome:** Updates, drivers, extra apps and help in one place once PikaOS is installed.

The Welcome app (Pika Hub) is the first thing you meet after installation, and the place you come back to whenever you want to tune your system. It streamlines setup for new users while still offering the advanced knobs experienced users want. No terminal required (unless you prefer it).

**Key benefits:**

- Never miss critical drivers, codecs, or updates
- Switch desktops, shells, and kernels without hunting through documentation
- Install gaming and office stacks with one click
- Get help and report issues without leaving the app

<img src="/system-basics/pika-welcome-clean.png" alt="The PikaOS Welcome app" width="827" style="margin-top:16px">

> ℹ️ **Info:** The Welcome app opens automatically at startup for new users. Disable this with the `Show on startup` toggle at the bottom of the window.

## The app is organized into six sections {#the-app-is-organized-into-six-sections}

<div style="display:flex; flex-direction:column; gap:0.6em;">
  <div style="display:flex; gap:1em; align-items:baseline;">
    <strong style="min-width:11em;">Welcome</strong>
    <span>Overview and quick links: shell docs, tips, desktop shell switching, issue reporting.</span>
  </div>
  <div style="display:flex; gap:1em; align-items:baseline;">
    <strong style="min-width:11em;">Setup</strong>
    <span>Updates, drivers, printer support, Secure Boot, kernel manager, desktop switching.</span>
  </div>
  <div style="display:flex; gap:1em; align-items:baseline;">
    <strong style="min-width:11em;">Addons</strong>
    <span>Optional application bundles: creative tools, games, office suite.</span>
  </div>
  <div style="display:flex; gap:1em; align-items:baseline;">
    <strong style="min-width:11em;">Look</strong>
    <span>Appearance and shell customization.</span>
  </div>
  <div style="display:flex; gap:1em; align-items:baseline;">
    <strong style="min-width:11em;">Troubleshoot</strong>
    <span>Report a problem, browse known issues.</span>
  </div>
  <div style="display:flex; gap:1em; align-items:baseline;">
    <strong style="min-width:11em;">Community / Contribute</strong>
    <span>Ways to get help and participate in PikaOS.</span>
  </div>
</div>

# Highlights {#highlights}

The features most users reach for first.

## Secure Boot and Anti-Cheat {#secure-boot-and-anti-cheat}

Welcome can set up **Secure Boot** and the **anti-cheat boot mode** for you from Setup → **Secure Boot**. This is the easy path to playing **Easy Anti-Cheat (EAC v2)** games like Fortnite: the signing and boot configuration that used to be manual is handled with a few clicks.

<img src="/system-basics/pika-welcome-setup.png" alt="The PikaOS Welcome Setup page with Secure Boot and Switch desktop options" width="827" style="margin-top:16px">

For the full background on TPM 2.0 requirements, enrolling keys manually, and troubleshooting, see [Secure Boot](/guides/secure-boot) and [Anti-Cheat (EAC v2)](/gaming/anti-cheat).

## Switching Desktops, and Keeping the Old One {#switching-desktops-and-keeping-the-old-one}

Open Welcome, go to **Setup** and choose **Switch desktop**. You see what will be installed before you agree to it. The new desktop starts after a restart, and the old one stays installed in case you want it back.

From the Setup page you can switch between:

- GNOME
- KDE Plasma
- COSMIC
- Zoolander
- Hyprland
- Niri
- Mango

Desktops that were not on the ISO are fetched and installed through this same flow. See [Which ISO to Download](/getting-started/which-iso) and the [Editions Guide](/getting-started/editions) for what each desktop brings.

## Switching Shells for Your Window Manager {#switching-shells-for-your-window-manager}

Hyprland and Niri are bare window managers: they move and tile your windows, but the look and feel around them comes from a **shell**, the layered experience on top. Welcome lets you swap that shell at any time with **Switch desktop shell** on the Welcome page.

The shells you can pick from:

- **Otter Shell:** the PikaOS shell with layouts, keybinds, and its own companion app
- **Noctalia Shell:** a polished shell with quick settings and widgets
- **Dank Material Shell:** a Material Design take on the desktop

Switching does not touch your window manager setup, so you can try each one and go back whenever you like. Setup guides for the popular pairings:

- [Otter Shell on Hyprland](/guides/otter-shell-hyprland)
- [Otter Shell on Niri](/guides/otter-shell-niri)
- [Noctalia Shell on Hyprland](/guides/noctalia-hyprland)
- [Noctalia Shell on Niri](/guides/noctalia-niri)

Shell docs, gesture references, and launcher shortcuts are also a click away from the Welcome page under **Otter Shell docs** and **Shell tips**.

## Gaming and Office Metapackages {#gaming-and-office-metapackages}

The **Addons** section installs curated software bundles so a single entry point pulls in everything a use case needs:

- **Office suite:** LibreOffice for documents and spreadsheets
- **Fracture:** a native Vulkan FPS and aim trainer (~1 GB), handy for warming up or testing performance
- Gaming tools and compatibility packages are covered during first-run setup (see the [Post-Install Guide](/installation/post-install)) and the [Gaming Guide](/gaming/gaming-on-pikaos)

## Additional Software: Krita, OBS, Blender, and More {#additional-software-krita-obs-blender-and-more}

Also in **Addons**, pick the creative and utility apps you want:

<img src="/system-basics/pika-welcome-addons.png" alt="The PikaOS Welcome Addons page with creative and utility apps" width="827" style="margin-top:16px">

| App | What it is |
| :--- | :--- |
| **Krita painter** | Professional free painting program |
| **Blender 3D suite** | Free 3D creation suite |
| **OBS Studio** | Recording and live streaming |
| **Kdenlive video editor** | KDE non-linear video editor plus helpers |

Everything installs from the same list, with no repository hunting.

## Getting Help and Reporting Issues {#getting-help-and-reporting-issues}

The **Troubleshoot** section turns your system state into something you can share:

- **Report a problem:** checks this computer and gets you a link to show whoever helps you, so support starts from real data instead of guesswork
- **PikaOS wiki:** known issues and their solutions, searchable from the app

<img src="/system-basics/pika-welcome-troubleshoot.png" alt="The PikaOS Welcome Troubleshoot page" width="827" style="margin-top:16px">

Beyond that, the Welcome page and the **Community / Contribute** sections link the ways to interact with PikaOS: the Git forge for issues and merge requests, the [Discord community](https://discord.gg/Ky4tUXkMZE), and [Getting Involved](/getting-involved/overview) if you want to contribute development, design, or documentation.

# Setup Tasks {#setup-tasks}

The Setup section collects the essential maintenance in one place:

| Task | Description |
| :--- | :--- |
| **Update my system** | Update applications and system packages |
| **Setup printer support** | Install CUPS and printer drivers |
| **Open Driver Manager** | Drivers for graphics and other devices; see [NVIDIA Drivers](/hardware-and-drivers/nvidia-drivers) and [Device Manager](/system-basics/pikaos-device-manager) |
| **Open Kernel Manager** | Switch kernel versions and SCX schedulers; see [Kernel Manager](/system-basics/kernel-manager) |
| **Secure Boot** | Set up Secure Boot and the anti-cheat boot mode |
| **Switch desktop** | Change desktop environments with a preview of what gets installed |

> 💡 **Tip:** Each task is independent. Complete them in any order, or come back later. Nothing expires.

# Recommended Additions {#recommended-additions}

Hand-picked tools and packages for gamers and creative professionals:

## Gaming Essentials {#gaming-essentials}

| Package | Purpose |
| :--- | :--- |
| **PikaOS Game Utilities** | One-click install for Steam, Lutris, MangoHud, VKBasalt, Wine, Winetricks, and more |
| **Game Utilities Extras** | Additional launchers: Heroic Games Launcher and Bottles |

## Hardware Support {#hardware-support}

| Package | Purpose |
| :--- | :--- |
| **Device Configs for Controllers & VR Gear** | Udev rules for HID gamepads, VR devices, and specialty controllers |

> 💡 **Tip:** These additions are optional but highly recommended for an optimal gaming experience.