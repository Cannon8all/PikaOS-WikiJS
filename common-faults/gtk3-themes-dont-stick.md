# GTK3 Themes Don't Stick in GNOME {#gtk3-themes-dont-stick-in-gnome}

GTK3 theme changes revert after login; this fixes them.

# Problem {#problem}

The **GTK3 Theme** you set keeps randomly changing or resetting.

# Root Cause {#root-cause}

This is caused by the "Legacy (GTK3) Theme Scheme Auto Switcher" extension, which automatically syncs your GTK3 theme with Libadwaita's Dark/Light mode.

> ⚠️ **Warning:** This automatic switching isn't compatible with out-of-spec themes like **Whitesur** or custom GTK3 themes that don't follow the standard naming conventions.

# Solution {#solution}

Apply the setting through Extension Manager so it survives restarts:

## Step 1: Open Extension Manager {#step-1-open-extension-manager}

Install and open the **Extension Manager** application from your app launcher (if not already installed).

## Step 2: Disable Problematic Extension {#step-2-disable-problematic-extension}

Find and disable the following extension:

- **"Legacy (GTK3) Theme Scheme Auto Switcher"**

![Disabling the Legacy (GTK3) Theme Scheme Auto Switcher in Extension Manager](/extension-manager-disable-gtk3-switcher.png)

Once disabled, your GTK3 theme will remain consistent and won't reset automatically.

> 💡 **Tip:** You can re-enable this extension later if you need automatic dark/light mode switching for compatible themes.
