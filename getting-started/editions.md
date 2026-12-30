# PikaOS Desktop Editions Guide {#pikaos-desktop-editions-guide}

**PikaOS offers multiple editions to suit different preferences and hardware configurations.** Every edition ships the same PikaOS base. The real choice is your desktop environment.

Your desktop environment sets the graphical interface and workflow style: pick a familiar traditional desktop, or jump straight into a modern tiling window manager.

The installer detects your GPU and picks the driver automatically. There is no separate NVIDIA ISO. Two desktops come on the ISO and the rest are added after installing. See [Which ISO to Download](/getting-started/which-iso).

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## KDE Plasma - Familiar & Flexible {#kde-plasma---familiar--flexible}

<span style="background:#3a4049; color:#e8eaed; border-radius:6px; padding:2px 8px; font-size:12px;">On the ISO</span>

</div>


**Best for:** Windows users transitioning to Linux who want customization without complexity.

- **Philosophy:** Deeply adjustable, becomes exactly your desktop
- **Workflow:** Traditional desktop metaphor with modern features
- **Customization:** Extensive configuration options out of the box
- **Experience:** Familiar interface with powerful capabilities

**Availability:** included on both the Full and Minimal ISOs.

> 💡 **Tip:** KDE Plasma is ideal if you want a familiar Windows-like experience with endless customization options.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## GNOME - Focused & Calm {#gnome---focused--calm}

<span style="background:#3a4049; color:#9aa4b0; border-radius:6px; padding:2px 8px; font-size:12px;">Add after installing</span>

</div>


**Best for:** Users who prefer simplicity and minimal configuration. Ideal for first-time Linux users.

- **Philosophy:** Stays out of your way, focused on content
- **Workflow:** Mouse-first, intuitive gestures
- **Customization:** Minimal by default, extensible via extensions
- **Experience:** Calm, distraction-free interface

**Availability:** not offered by the installer. Add it after installing via **Welcome** → **Setup** → **Switch desktop** (see [Which ISO to Download](/getting-started/which-iso#pick-a-desktop-environment)).

> 💡 **Tip:** GNOME is perfect if you want the computer to stay out of your way and focus on your work.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## COSMIC - Modern Rust Desktop {#cosmic---modern-rust-desktop}

<span style="background:#3a4049; color:#9aa4b0; border-radius:6px; padding:2px 8px; font-size:12px;">Add after installing</span>

</div>


**Best for:** Users who want innovation and a unique desktop experience built from the ground up.

- **Philosophy:** Built in Rust, designed for productivity and modern workflows
- **Workflow:** Tiling support, intelligent workspaces, workspace overview
- **Customization:** Growing ecosystem with focus on usability
- **Experience:** Innovative desktop environment with forward-thinking design

**Availability:** not offered by the installer. Add it after installing via **Welcome** → **Setup** → **Switch desktop** (see [Which ISO to Download](/getting-started/which-iso#pick-a-desktop-environment)).

> ⚠️ **Note:** COSMIC is in early development by System76. The PikaOS COSMIC edition may be experimental and subject to change.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## Zoolander - PikaOS Native Compositor {#zoolander---pikaos-native-compositor}

<span style="background:#3a4049; color:#e8eaed; border-radius:6px; padding:2px 8px; font-size:12px;">On the ISO</span>

</div>


**Best for:** Users who want the window manager developed in-house for PikaOS, configured entirely in Lua.

- **Philosophy:** Built from scratch on Zooland, PikaOS's own compositor library with its own Wayland wire implementation
- **Workflow:** Tiling, scrolling, floating and spatial layouts, configured in a single Lua file that reloads on save
- **Customization:** Extensive built-in effects, GLSL shaders, switchers and accessibility options; runs alongside Otter Shell for bar, launcher and notifications
- **Experience:** Vulkan 1.3 rendering, HDR, variable refresh rate, fullscreen tearing and crash recovery built in

**Availability:** included on both the Full and Minimal ISOs, and the default session. Switch to it anytime via **Welcome** → **Setup** → **Switch desktop**.

> 💡 **Tip:** Zoolander is the only edition maintained by the PikaOS team itself. See the [official Zoolander documentation](https://docs.otter-shell.org/zoolander/overview) for the full feature list.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## Niri - Scrollable Tiling {#niri---scrollable-tiling}

<span style="background:#3a4049; color:#9aa4b0; border-radius:6px; padding:2px 8px; font-size:12px;">Add after installing</span>

</div>


**Best for:** Users who prefer unconventional workflows and smooth animations.

- **Philosophy:** Vertical scrollable tiling with unique interaction model
- **Workflow:** Keyboard-driven, vertical workspace organization
- **Customization:** Configurable via KDL (`Kdl DSL`) configuration language
- **Experience:** Learn by using it, unconventional but powerful

**Availability:** not offered by the installer. Add it after installing via **Welcome** → **Setup** → **Switch desktop** (see [Which ISO to Download](/getting-started/which-iso#pick-a-desktop-environment)).

> 💡 **Tip:** Niri is ideal if you want to experiment with a unique tiling approach and learn by using it.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## Hyprland - Polished Tiling {#hyprland---polished-tiling}

<span style="background:#3a4049; color:#9aa4b0; border-radius:6px; padding:2px 8px; font-size:12px;">Add after installing</span>

</div>


**Best for:** Keyboard-first users who want modern aesthetics without manual configuration.

- **Philosophy:** Dynamic tiling with motion and flexibility
- **Workflow:** Keyboard-driven, window auto-arrangement
- **Customization:** Pre-configured but fully customizable via Lua scripts
- **Experience:** Modern, animated tiling window manager

**Availability:** not offered by the installer. Add it after installing via **Welcome** → **Setup** → **Switch desktop** (see [Which ISO to Download](/getting-started/which-iso#pick-a-desktop-environment)).

> 💡 **Tip:** Hyprland is perfect if you want a modern tiling workflow with beautiful animations already dialed in.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

<div class="fault-head" style="justify-content:space-between;">

## Mango - Lightweight Tiling {#mango---lightweight-tiling}

<span style="background:#3a4049; color:#9aa4b0; border-radius:6px; padding:2px 8px; font-size:12px;">Add after installing</span>

</div>


**Best for:** People who want a lean tiling desktop with little else on the screen.

- **Philosophy:** Built on dwl and wlroots, keeping the lightweight, fast-build philosophy while adding day-to-day features without the bloat
- **Workflow:** Tiling with tags instead of workspaces, each tag keeping its own layout; keyboard-driven
- **Customization:** Configured with a dwl-style config file; runs alongside Otter Shell for bar, launcher and notifications
- **Experience:** Lean and fast, with excellent Xwayland support for running X11 apps

**Availability:** not offered by the installer. Add it after installing via **Welcome** → **Setup** → **Switch desktop** (see [Which ISO to Download](/getting-started/which-iso#pick-a-desktop-environment)).

> 💡 **Tip:** Mango is ideal if you want almost nothing between you and your windows, the lightest tiling edition PikaOS offers.

</div>

# Converting Between Editions {#converting-between-editions}

Side-by-side installs are not officially supported.

To change desktops, install Zoolander with Otter Shell or KDE Plasma first, then open **Welcome** → **Setup** → **Switch desktop**: you see what will be installed before you agree, and the previous desktop stays available after a restart.

See [Which ISO to Download](/getting-started/which-iso#pick-a-desktop-environment).

> ⚠️ **Warning:** Swapping desktop packages by hand is technically possible, but it's unsupported and tends to leave conflicting configuration behind. Use the Switch desktop flow instead, and back up your data first.
