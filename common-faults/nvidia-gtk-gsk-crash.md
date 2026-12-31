---
title: NVIDIA GTK GSK Renderer Crash Fix
published: true
---

# NVIDIA GTK GSK Renderer Crash Fix {#nvidia-gtk-gsk-renderer-crash-fix}

NVIDIA drivers can crash GTK4/GSK apps; this workaround stops it.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

**GTK applications fail to open** or crash immediately when using the proprietary NVIDIA driver.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

Some versions of the **proprietary NVIDIA driver** are incompatible with the **GSK Vulkan Renderer** that GTK 4.16+ uses by default. This causes any GTK-based application (like GNOME Software, Settings, etc.) to crash on startup.

> ⚠️ **Warning:** This issue specifically affects systems running both NVIDIA proprietary drivers and newer GTK applications using the Vulkan renderer.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Solution {#solution}

You have two options:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Option A: Upgrade Your NVIDIA Driver (Recommended) {#option-a-upgrade-your-nvidia-driver-recommended}

Update your system to get the latest NVIDIA driver version, which may include fixes for this compatibility issue:

```bash
pikman upgrade
```

After upgrading, reboot and test if GTK applications work properly.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Option B: Switch Back to OpenGL GSK Renderer {#option-b-switch-back-to-opengl-gsk-renderer}

If upgrading doesn't resolve the issue, you can force GTK to use the OpenGL renderer instead of Vulkan:

#### Step 1: Create Configuration Directory {#step-1-create-configuration-directory}

```bash
mkdir -p ~/.config/environment.d/
```

#### Step 2: Create Environment Config File {#step-2-create-environment-config-file}

```bash
touch ~/.config/environment.d/gsk.conf
```

#### Step 3: Add OpenGL Renderer Setting {#step-3-add-opengl-renderer-setting}

Add this line to the configuration file:

```bash
echo -e "GSK_RENDERER=opengl" | tee -a ~/.config/environment.d/gsk.conf
```

#### Step 4: Log Out and Back In {#step-4-log-out-and-back-in}

For the environment variable to take effect, log out of your session and back in (or reboot):

```bash
sudo reboot
```

> 💡 **Tip:** This setting applies system-wide to all GTK applications. You can verify it's active by checking if GTK apps launch without crashing.

</div>

</div>