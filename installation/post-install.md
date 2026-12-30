---
title: Post Install
description: 
published: true
date: 2026-12-28T00:59:07.806Z
tags: 
editor: markdown
dateCreated: 2026-12-12T20:10:56.384Z
---

# PikaOS Post-Installation Setup Guide {#pikaos-post-installation-setup-guide}

**Essential first steps after installing PikaOS.** This guide covers the initial boot experience, Welcome app configuration, system updates, and recommended setup procedures for a smooth start with your new system.



<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Immediate Actions After Installation {#immediate-actions-after-installation}

When installation completes and system prompts reboot:

1. **Remove USB drive** when prompted (or before reboot)
2. System begins automatic restart sequence
3. Wait for PikaOS bird logo to appear on screen
4. **Press Enter** at the bird logo to start your new system


> 💡 **Tip:** Take your time through the wizard. It guides you through essential configuration steps tailored to your system and preferences.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 1</span>
## Welcome {#step-1-welcome}

</div>

The wizard opens on the "Welcome to PikaOS" overview with the remaining tasks listed. Open the next step to continue, or skip for now and come back later. The same settings stay available in the Welcome app (Pika Hub), so nothing is lost by deferring.

![The PikaOS welcome wizard overview, step 1 of 8](/post-install-images/post-install-welcome.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 2</span>
## Internet {#step-2-internet}

</div>

This step will try to setup the network for you, or you can continue without a connection and update later. If you defer, run `pikman upgrade` soon after first boot.

![The PikaOS First Setup Internet step, step 2 of 8](/post-install-images/post-install-internet.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 3</span>
## Create your account {#step-3-create-your-account}

</div>

Choose the name and password you will use to sign in and approve system changes; the hostname defaults to `pikaos`, this is the name that will be displayed across your network for your device.

![The PikaOS First Setup Create your account step, step 3 of 8](/post-install-images/post-install-account.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 4</span>
## System Updates {#step-4-system-updates}

</div>

- Press **Check for updates**
- Press **Install changes**

Review available updates and install them here, or continue and update later. Updating now installs the latest security patches, updates all installed applications, ensures the kernel is current, and fixes any installation-time issues.


![The PikaOS First Setup System Updates step, step 4 of 8](/post-install-images/post-install-updates.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 5</span>
## Drivers for your hardware {#step-5-drivers-for-your-hardware}

</div>

- Press **Check for updates**
- Select the drivers that your device needs
- Press **Install changes**

The installer already detects your GPU and installs the right driver at install time: newer NVIDIA cards get the current driver, while older cards get the [NVIDIA 580 legacy driver](/hardware-and-drivers/nvidia-580-legacy-setup) together with the LTS kernel. In this step you can refresh the list, install drivers for any other hardware, and review what is already in place.

![The PikaOS First Setup Drivers step, step 5 of 8](/post-install-images/post-install-drivers.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 6</span>
## Media codecs {#step-6-media-codecs}

</div>

Install additional video playback and encoding packages; if everything is already installed, the page says so. The codecs complement the media apps you can add later in the Welcome app (VLC, MPV, ...).

![The PikaOS First Setup Media codecs step, step 6 of 8](/post-install-images/post-install-codecs.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 7</span>
## Ready for gaming {#step-7-ready-for-gaming}

</div>

Add PikaOS gaming tools, launchers, and compatibility packages. Once setup is done, see the [Gaming Guide](/gaming/gaming-on-pikaos) learn how to further configure your system optimally for gaming.

![The PikaOS First Setup Ready for gaming step, step 7 of 8](/post-install-images/post-install-gaming.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">Step 8</span>
## You're all set {#step-8-youre-all-set}

</div>

Restart to finish setup. The wizard will now reboot. 
After the reboot you can manage drivers and optional software later in the Welcome app and the PikaOs Device manager.

![The PikaOS First Setup You're all set step, step 8 of 8](/post-install-images/post-install-finish.png)

</div>

# Congratulations! {#congratulations}

You've successfully completed the initial PikaOS setup. Your system is now ready for regular use with:

- ✅ Latest updates and security patches installed
- ✅ Properly configured desktop environment
- ✅ Essential applications available
- ✅ Foundation for advanced customization laid

**Next steps:** Explore the [Gaming Guide](/gaming/gaming-on-pikaos) if you want to start playing games, or dive into [System Basics](/system-basics/pikman-cli) to master PikaOS tools and commands.
