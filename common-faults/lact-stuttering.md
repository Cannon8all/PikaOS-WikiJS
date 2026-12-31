---
title: LACT - Fix Performance and Stuttering Issues
published: true
---

# LACT - Fix Performance and Stuttering Issues {#lact---fix-performance-and-stuttering-issues}

LACT exposes GPU performance profiles that fix stuttering on AMD cards.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

Experiencing **stuttering** or **performance drops** in games on hybrid laptops with dedicated GPUs.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

Your GPU may not be using the correct power profiles, causing it to remain in a low-power state even during demanding tasks like gaming.

> 💡 **What is LACT?**  
> Linux Advanced Control Tool (LACT) provides a GUI for controlling AMD and NVIDIA GPUs on Linux. It allows you to adjust power profiles, fan curves, and performance settings.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Solution: Configure GPU Performance Profile {#solution-configure-gpu-performance-profile}

Install LACT and set a stable performance profile:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 1: Install LACT {#step-1-install-lact}

Open a terminal and run:

```bash
pikman update && pikman install lact
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 2: Launch LACT {#step-2-launch-lact}

You can start LACT from your app launcher, or run it via terminal:

```bash
lact
```

**Official Package Info:** [LACT on GitHub](https://github.com/ilya-zlobintsev/LACT)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 3: Configure Performance Settings {#step-3-configure-performance-settings}

1. **Select Your Dedicated GPU**  

   In the main window, select your dedicated GPU from the device list.

2. **Navigate to OC Tab**  

   Click on the **OC** (Overclocking) tab in the sidebar.

3. **Adjust Performance Level**  

   Under the **Performance** section:

   - Find **Performance Level** dropdown
   - Change from Automatic to Manual

4. **Set Power Profile Mode**  

   In the same section:

   - Find **Power Profile Mode** dropdown
   - Change from BOOTUP_DEFAULT to 3D_FULL_SCREEN

5. **Apply and Save**  

   Click the **Apply** or **Save** button to commit changes.

![The LACT main window with the dedicated GPU selected and the Default settings profile](/screenshots/lact_pika_settings_1.png)

![Performance Level set to Manual in the OC tab](/screenshots/lact_pika_settings_2.png)

![Power Profile Mode set to 3D_FULL_SCREEN, then press Apply](/screenshots/lact_pika_settings_3.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 4: Reboot (Recommended) {#step-4-reboot-recommended}

As a precaution, reboot your system after making these changes:

```bash
sudo reboot
```

> 💡 **Tip:** After rebooting, verify that the settings persist by checking them again in LACT before launching games.

</div>

</div>