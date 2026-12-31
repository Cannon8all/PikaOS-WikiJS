---
title: "KWin Bug: Unsupported Screen Format RA24 (AMD GPUs)"
published: true
---

# KWin Bug: Unsupported Screen Format RA24 (AMD GPUs) {#kwin-bug-unsupported-screen-format-ra24-amd-gpus}

AMD GPUs can freeze KWin when the desktop reports an unsupported RA24 format.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

A critical regression in **KWin (Wayland)** can cause Plasma to repeatedly crash or fail to initialize on systems using newer AMD graphics cards, such as the **Radeon RX 9070**.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Error Messages {#error-messages}

You may see these errors in system logs:

- amdgpu: [drm] *ERROR* Unsupported screen format RA24 little-endian
- kwin_wayland: Atomic modeset commit failed! Invalid argument
- kwin_wayland: Applying output configuration failed!

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

This is a **kernel/DRM rendering issue** where the hardware cursor initialization fails with certain AMD GPU firmware configurations. The problem affects atomic modeset commits when using hardware-accelerated cursors.

> ⚠️ **Note:** This is an upstream regression affecting newer AMD GPUs. A permanent fix requires kernel and Mesa updates.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Temporary Workaround: Enable Software Cursor {#temporary-workaround-enable-software-cursor}

Until a permanent upstream patch is applied, you can force KWin to use a software-based mouse cursor instead of hardware-driven DRM rendering. This bypasses the faulty screen format initialization.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Step-by-Step Fix {#step-by-step-fix}

**1. Open Environment Configuration File**

```bash
sudo nano /etc/environment
```

**2. Add Cursor Override Setting**

Add this line to the bottom of the file:

```ini
KWIN_FORCE_SW_CURSOR=1
```

**3. Save and Exit**

- Press `Ctrl+O`, then Enter to save
- Press `Ctrl+X` to exit nano

**4. Reboot Your System**

```bash
sudo reboot
```

</div>