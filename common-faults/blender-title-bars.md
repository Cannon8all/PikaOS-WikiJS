---
title: Blender Missing Title Bars - GNOME
published: true
---

# Blender Missing Title Bars - GNOME {#blender-missing-title-bars---gnome}

Blender windows lose their title bars under GNOME on PikaOS.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

Blender has an issue on GNOME that won't display the title bar on the main window or popup windows.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

- **Blender** dropped libdecor support
- **GNOME** doesn't support XDG Server Side Decorations

> ⚠️ **Note:** This is a known upstream issue being tracked by Blender developers: [Issue #148350](https://projects.blender.org/blender/blender/pulls/148350)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Solutions {#solutions}

Two routes fix or work around the missing title bars:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Option A: Wait for Official Fix {#option-a-wait-for-official-fix}

The Blender team is working on resolving this issue. You can track progress at the official project page.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Option B: Launch in X11 Mode (Terminal) {#option-b-launch-in-x11-mode-terminal}

Launch Blender from a terminal using environment variables to force X11 mode:

```
WAYLAND_DISPLAY="" blender & disown
```

**What this does:**

- `WAYLAND_DISPLAY=""`: Forces X11 compatibility mode
- `& disown`: Detaches the process so closing the terminal doesn't close Blender

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Option C: Use Menu Editor (Recommended) {#option-c-use-menu-editor-recommended}

Install **Menu Libre** to edit the application launcher:

#### Step 1: Install Menu Libre {#step-1-install-menu-libre}

```
pikman install menulibre
```

#### Step 2: Edit Blender Entry {#step-2-edit-blender-entry}

1. Open **Menu Editor** from your app launcher
2. Find and select **Blender** in the list
3. Add this to the command line field:

```
env WAYLAND_DISPLAY= blender %f
```

![Editing the Blender entry in Menu Editor](/screenshots/gnome_fix_blender_tittlebar_menu_editor.png)

4. Save changes

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Option D: Manual Desktop File Edit {#option-d-manual-desktop-file-edit}

Edit the Blender desktop file directly:

**Location:** `~/.local/share/applications/blender.desktop`

**Add or modify this line:**

```
Exec=env WAYLAND_DISPLAY= blender %f
```

> 💡 **Tip:** After making changes to desktop files, log out and back in for the changes to take effect.

</div>

</div>