---
title: GTK3 Themes Don't Stick in GNOME
published: true
---

# GTK3 Themes Don't Stick in GNOME {#gtk3-themes-dont-stick-in-gnome}

GTK3 theme changes revert after login; this fixes them.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

The **GTK3 Theme** you set keeps randomly changing or resetting.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

This is caused by the "Legacy (GTK3) Theme Scheme Auto Switcher" extension, which automatically syncs your GTK3 theme with Libadwaita's Dark/Light mode.

> ⚠️ **Warning:** This automatic switching isn't compatible with out-of-spec themes like **Whitesur** or custom GTK3 themes that don't follow the standard naming conventions.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Solution {#solution}

Apply the setting through Extension Manager so it survives restarts:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 1: Open Extension Manager {#step-1-open-extension-manager}

Install and open the **Extension Manager** application from your app launcher (if not already installed).

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 2: Disable Problematic Extension {#step-2-disable-problematic-extension}

Find and disable the following extension:

- **"Legacy (GTK3) Theme Scheme Auto Switcher"**

![Disabling the Legacy (GTK3) Theme Scheme Auto Switcher in Extension Manager](/extension-manager-disable-gtk3-switcher.png)

Once disabled, your GTK3 theme will remain consistent and won't reset automatically.

> 💡 **Tip:** You can re-enable this extension later if you need automatic dark/light mode switching for compatible themes.

</div>

</div>