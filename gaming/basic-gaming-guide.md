---
title: Basic Gaming Guide
published: true
---

# Basic Gaming Guide

A beginner-friendly walk through how PikaOS shows games on screen: Wayland, Xwayland, and what to set in Steam for Proton and native games.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Wayland and Xwayland in Short {#wayland-and-xwayland-in-short}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Wayland {#wayland}

Wayland is the modern display protocol that the PikaOS desktops and window manager editions use natively. Games that speak Vulkan, or have native Wayland support, render straight to it, which means less overhead and cleaner fullscreen behaviour.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Xwayland {#xwayland}

Xwayland is the compatibility layer that runs old X11 games on top of Wayland. X11 games are very common: most Windows games played through Proton, many launchers, and older Linux titles. Xwayland translates their calls so they run unchanged, and in most cases you will never notice it.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### When It Matters {#when-it-matters}

For the vast majority of games you do not need to configure anything: the correct layer is chosen for you automatically. You only need to care when a game refuses to launch, shows a blank window, or misbehaves in fullscreen, and the launch options in the next card are the standard fixes for those cases.

> 💡 **Tip:** If a game works on X11 but not on Wayland, or the other way round, that is a clue about which layer it needs, and the launch options below address exactly that.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Starting Games in Steam on Wayland {#starting-games-in-steam-on-wayland}

Steam on PikaOS runs under Wayland, and its games run through the correct layer automatically. These are the only settings worth touching.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Proton Games {#proton-games}

Proton runs Windows games through Valve's compatibility tool. On a Wayland desktop Proton delivers them through Xwayland, which is exactly what most of them expect, so a plain launch works.

| Setting | Value | Notes |
| :--- | :--- | :--- |
| Compatibility | Proton Experimental or the newest stable Proton | Enable in Steam settings under Compatibility |
| Launch options | Leave empty to start | Add Gamescope or MangoHud below if you want |
| Gamescope wrapper | `gamescope %command%` | Optional scaling, frame limiting and fullscreen handling on Wayland |

> 💡 **Tip:** Put `MANGOHUD=1` in front of any command to get an on-screen performance overlay: `MANGOHUD=1 gamescope %command%`.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Native Games {#native-games}

Native Linux games pick their display driver themselves. Most are already fine on Wayland, and the rest fall back to Xwayland automatically.

| Setting | Value | Notes |
| :--- | :--- | :--- |
| Launch options | Leave empty to start | Try this first |
| Force native Wayland | `SDL_VIDEODRIVER=wayland %command%` | For SDL2 games that support Wayland |
| Force X11 | `SDL_VIDEODRIVER=x11 %command%` | If a game misbehaves natively on Wayland |

> ⚠️ **Warning:** Only force `SDL_VIDEODRIVER=wayland` on games that really support it. On games that do not, the launch will fail straight away.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Checking What Works {#checking-what-works}

ProtonDB and the game's own store page list whether a title is known to work under Proton or natively on Wayland. When in doubt, launch with empty options first and add the wrappers above only if something breaks.

</div>

</div>