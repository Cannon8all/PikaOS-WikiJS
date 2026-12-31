---
title: Pika Welcome
description: 
published: true
date: 2026-12-29T04:28:38.410Z
tags: 
editor: markdown
dateCreated: 2026-12-12T20:11:49.956Z
---

# PikaOS Welcome {#pikaos-welcome}

---

> 💡 **PikaOS Welcome:** Updates, drivers, extra apps and help in one place once PikaOS is installed.

The Welcome app is the first thing you meet after installation, and the place you come back to whenever you want to tune your system. It streamlines setup for new users while still offering the advanced knobs experienced users want. No terminal required (unless you prefer it).

**Key benefits:**

- Never miss critical drivers, codecs, or updates
- Switch desktops, shells, and kernels without hunting through documentation
- Install gaming and office stacks with one click
- Get help and report issues without leaving the app

<img src="/system-basics/pika-welcome-clean.png" alt="The PikaOS Welcome app" width="827" style="margin-top:16px">

> ℹ️ **Info:** The Welcome app opens automatically at startup for new users. Disable this with the `Show on startup` toggle at the bottom of the window.



<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Highlights {#highlights}

The features most users reach for first.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Secure Boot and Anti-Cheat {#secure-boot-and-anti-cheat}

Welcome can set up **Secure Boot** and the **anti-cheat boot mode** for you from Setup → **Secure Boot**. 
This is the easy path to playing **Easy Anti-Cheat (EAC v2)** games like Fortnite: the signing and boot configuration that used to be manual is handled with a few clicks.

<img src="/system-basics/pika-welcome-setup.png" alt="The PikaOS Welcome Setup page with Secure Boot and Switch desktop options" width="827" style="margin-top:16px">

For the full background on TPM 2.0 requirements, enrolling keys manually, and troubleshooting, see [Secure Boot](/guides/secure-boot) and [Anti-Cheat (EAC v2)](/gaming/anti-cheat).

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Switching Desktops, and Keeping the Old One {#switching-desktops-and-keeping-the-old-one}
Open Welcome, go to **Setup** and choose **Switch desktop**. You see what will be installed before you agree to it. 

Desktops that were not on the ISO are fetched and installed through this same flow. See the [Editions Guide](/getting-started/editions) for what each desktop brings.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### You can switch between:

- GNOME
- KDE Plasma
- COSMIC
- Zoolander
- Hyprland
- Niri
- Mango

</div>

The new desktop starts after a restart, and the old one stays installed in case you want it back.
<img src="/system-basics/pika-welcome-setup.png" alt="The PikaOS Welcome Setup page with the Switch desktop option" width="827" style="margin-top:16px">


</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Switching Shells for Your Window Manager {#switching-shells-for-your-window-manager}
Open Welcome, go to **Welcome** and choose **Switch desktop shell**.

Hyprland and Niri are bare window managers: they move and tile your windows, but the look and feel around them comes from a **shell**, the layered experience on top. Welcome lets you swap that shell at any time with **Switch desktop shell** on the Welcome page.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### The shells you can pick from are:

- **Otter Shell:** the PikaOS shell with layouts, keybinds, and its own companion app
- **Noctalia Shell:** a polished shell with quick settings and widgets
- **Dank Material Shell:** a Material Design take on the desktop

</div>

Switching does not touch your window manager setup, so you can try each one and go back whenever you like.

Shell docs, gesture references, and launcher shortcuts are also a click away from the Welcome page under **Otter Shell docs** and **Shell tips**.

<img src="/system-basics/pika-welcome-clean.png" alt="The PikaOS Welcome page with the Switch desktop shell option" width="827" style="margin-top:16px">

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Gaming and Office Metapackages {#gaming-and-office-metapackages}

The **Addons** section installs curated software bundles so a single entry point pulls in everything a use case needs:

- **Install media codecs:** video playback and encoding packages for the apps you use
- **Controller and VR udev rules:** device rules so gamepads, VR headsets, and specialty controllers work out of the box
- **Microsoft TrueType fonts:** Microsoft fonts for documents that need them
- **Kdenlive video editor:** KDE non-linear video editor plus helpers
- **Krita painter:** professional free painting program
- **Blender:** free 3D creation suite
- **OBS Studio:** recording and live streaming
- **Fracture:** a native Vulkan FPS and aim trainer (~1 GB), handy for warming up or testing performance
- **Office suite:** LibreOffice for documents and spreadsheets


<img src="/system-basics/pika-welcome-addons.png" alt="The PikaOS Welcome Addons page with the Office suite and gaming options" width="827" style="margin-top:16px">

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Additional Software: Krita, OBS, Blender, and More {#additional-software-krita-obs-blender-and-more}

Also in **Addons**, pick the creative and utility apps you want:

<img src="/system-basics/pika-welcome-addons.png" alt="The PikaOS Welcome Addons page with creative and utility apps" width="827" style="margin-top:16px">

Everything installs from the same list, with no repository hunting.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Getting Help and Reporting Issues {#getting-help-and-reporting-issues}

The **Troubleshoot** section turns your system state into something you can share:

- **Report a problem:** checks this computer and gets you a link to show whoever helps you, so support starts from real data instead of guesswork
- **PikaOS wiki:** known issues and their solutions, searchable from the app
<img src="/system-basics/pika-welcome-troubleshoot.png" alt="The PikaOS Welcome Troubleshoot page" width="827" style="margin-top:16px">


**The Welcome page** and the **Community / Contribute** have additional sections to connect you with the PikaOS community:

- The Git forge, where you can report issues and open merge requests
- The [Discord community](https://discord.gg/Ky4tUXkMZE) for chatting with other users
- [Getting Involved](/getting-involved/overview) if you want to contribute development, design, or documentation

</div>