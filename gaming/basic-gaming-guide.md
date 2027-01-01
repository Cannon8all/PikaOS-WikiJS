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

Wayland is the modern display protocol that the PikaOS desktops and window manager editions use natively. Games that speak Vulkan, or have native Wayland support, render straight to it, which means less overhead, cleaner fullscreen behaviour and lower input latency than any compatibility layer. Make this the first option to try for every game.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Xwayland {#xwayland}

Xwayland is the compatibility layer that runs X11 applications on top of Wayland. Most Windows games played through Proton, many launchers, and older Linux titles reach the screen through it. It works a lot of the time, but the extra translation layer adds overhead and, with it, worse input lag, so it is no longer usually the best option. Keep it as the fallback for games that genuinely do not run natively on Wayland.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### When It Matters {#when-it-matters}

Start every game on Wayland and only reach for Xwayland when something breaks: a game that refuses to launch, shows a blank window, or misbehaves in fullscreen usually wants that route, and the launch options in the next card are the standard fixes for those cases.

> 💡 **Tip:** If a game only behaves correctly through Xwayland, or only on Wayland, that is a clue about which layer it needs, and the launch options below address exactly that.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Starting Games in Steam on Wayland {#starting-games-in-steam-on-wayland}

Steam on PikaOS runs under Wayland. Games pick the best layer for them, but since Wayland is the lower-overhead path, try it first and treat the compatibility options below as fallbacks. These are the only settings worth touching.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Proton Games {#proton-games}

Proton runs Windows games through Valve's compatibility tool. Most Windows titles arrive through the Xwayland route by default: it works a lot of the time, but at the overhead and input lag cost described above, so where a game offers a native or Vulkan path, try that first and fall back to the plain Proton launch when it does not.

**Wayland launch options:**

- Leave empty to start: most Proton titles launch fine as they are
- `PROTON_ENABLE_WAYLAND=1 %command%` to run the game on Proton's native Wayland backend instead of Xwayland (experimental)

| Recommended build | Notes |
| :--- | :--- |
| **Proton-Cachy** | CachyOS build of Proton; the recommended default |
| **Proton-GE** | Community build with extra fixes; pick it when a title needs it |
| **Proton-Wineland** | Proton build for the Wayland-native route; try it first on Wayland |

> 💡 **Tip:** Enable your chosen build in Steam settings under Compatibility before launching a game.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Native Games {#native-games}

Native Linux games pick their display driver themselves. Most are already fine on Wayland, and the rest fall back to Xwayland automatically.

**Wayland launch options:**

- Leave empty to start: most native games are already Wayland-ready
- `SDL_VIDEODRIVER=wayland %command%` to force the native Wayland driver on SDL2 games that support it
- `SDL_VIDEODRIVER=x11 %command%` if a game misbehaves natively on Wayland

| Game type | Wayland behaviour |
| :--- | :--- |
| Vulkan or native Wayland game | Renders straight on Wayland |
| SDL2 game with Wayland support | Uses Wayland, or the forced driver above |
| Game without native Wayland support | Runs through Xwayland automatically |

> ⚠️ **Warning:** Only force `SDL_VIDEODRIVER=wayland` on games that really support it. On games that do not, the launch will fail straight away.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Checking What Works {#checking-what-works}

ProtonDB and the game's own store page list whether a title is known to work under Proton or natively on Wayland. When in doubt, launch with empty options first and add the options above only if something breaks.

</div>

</div>