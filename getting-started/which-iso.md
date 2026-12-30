Every ISO ships the same PikaOS: a Debian Sid base, a custom performance kernel, the latest Mesa and NVIDIA drivers, and the gaming stack. What changes is how much is on the disc and which desktops the installer offers.

# Full or Minimal {#full-or-minimal}

Both ISOs install the same PikaOS. Pick the size that fits your situation.

<div style="display:flex; flex-wrap:wrap; gap:12px;">

<div style="flex:1 1 260px; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px;">

<div style="font-weight:700; font-size:16px; color:#e8eaed;">Full ISO</div>

- Size: 6.7 GB
- Installer: graphical
- Live desktop to try first: yes
- Apps on the disc: browsers, office suite, gaming apps, NVIDIA drivers
- Internet needed: no
- Desktops offered: Zoolander with Otter Shell, KDE Plasma
- Best for: trying PikaOS first or installing offline

[Download →](https://pika-os.com/#editions)

</div>

<div style="flex:1 1 260px; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px;">

<div style="font-weight:700; font-size:16px; color:#e8eaed;">Minimal ISO</div>

- Size: 1 GB
- Installer: text
- Live desktop to try first: no
- Apps on the disc: none; downloaded during install
- Internet needed: yes for a desktop, no for the base system
- Desktops offered: Zoolander with Otter Shell, KDE Plasma, or a base system only
- Best for: a small download with only the parts you choose

[Download →](https://pika-os.com/#editions)

</div>

</div>

> **Note:** Both ISOs work with NVIDIA cards. The installer detects the card and picks the driver: newer cards get the current open driver, older cards that need the 580 driver get it together with the LTS kernel. The live desktop on the Full ISO does the same. There is no separate Standard or NVIDIA ISO to choose.

# Before you install {#before-you-install}

Both installers show a review screen before they format a drive or install anything.

- **Install alongside:** Put PikaOS next to Windows or another Linux. The installer finds free space, or shrinks an NTFS, ext4 or Btrfs partition to make some, and tells you why when it can't. The other system's boot loader stays as it is. You need a UEFI PC and a GPT drive.
- **First Setup:** After a graphical install, First Setup opens on the first start. It creates your account, then offers drivers and extra apps. Welcome takes over from there.

# Pick a desktop environment {#pick-a-desktop-environment}

Two desktops come with the installer, and you can add others later. They all run on the same PikaOS base.

**Desktop environments**

<div style="display:flex; flex-wrap:wrap; gap:12px;">
<a href="/getting-started/editions#kde-plasma---familiar--flexible" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">KDE Plasma</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Traditional desktop</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">On the ISO</div><div style="font-size:13px; color:#c6cdd6;">Familiar and highly adjustable, the most Windows-like option out of the box. A gentler choice if tiling feels like too much.</div></a>
<a href="/getting-started/editions#gnome---focused--calm" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">GNOME</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Traditional desktop</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">Add after installing</div><div style="font-size:13px; color:#c6cdd6;">Simple and distraction-free, the most MacOS-like option.</div></a>
<a href="/getting-started/editions#cosmic---modern-rust-desktop" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">COSMIC</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Tiling desktop (Rust)</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">Add after installing</div><div style="font-size:13px; color:#c6cdd6;">Modern desktop with tiling, workspaces and room to grow.</div></a>
</div>

**Window managers**

<div style="display:flex; flex-wrap:wrap; gap:12px;">
<a href="/getting-started/editions#zoolander---pikaos-native-compositor" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">Zoolander with Otter Shell</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Tiling, scrolling or floating windows</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">On the ISO, default</div><div style="font-size:13px; color:#c6cdd6;">Bar, launcher, notifications and settings come from Otter Shell. Panels go where you want, colors follow your wallpaper, Lua config reloads on save.</div></a>
<a href="/getting-started/editions#hyprland---polished-tiling" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">Hyprland</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Tiling compositor</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">Add after installing</div><div style="font-size:13px; color:#c6cdd6;">Smooth animations, transparency and extensive theming. Requires comfort with config files.</div></a>
<a href="/getting-started/editions#niri---scrollable-tiling" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">Niri</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Scrollable tiling compositor</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">Add after installing</div><div style="font-size:13px; color:#c6cdd6;">Windows in an infinite horizontal strip, keyboard-first. Lightweight and preconfigured, but expect a learning curve.</div></a>
<a href="/getting-started/editions#mango---lightweight-tiling" style="flex:1 1 240px; display:block; background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 16px; text-decoration:none; color:#c6cdd6;"><div style="font-weight:700; font-size:15px; color:#e8eaed;">Mango</div><div style="font-size:12px; color:#ffde34; margin:4px 0;">Lightweight tiling compositor</div><div style="font-size:13px; color:#9aa4b0; margin-bottom:6px;">Add after installing</div><div style="font-size:13px; color:#c6cdd6;">For people who want little else on the screen.</div></a>
</div>

The desktops marked "add after installing" are packaged and configured for PikaOS too and update with the rest of the system, but the installer doesn't offer them.

Install Zoolander or KDE Plasma first, then open **Welcome → Setup → Switch desktop**. You see what will be installed before you agree. The new desktop starts after a restart, and the old one stays installed in case you want it back.

> **Note:** New to Linux? Start with a desktop that comes on the ISO: Zoolander with Otter Shell or KDE Plasma. The tiling options offer the most customization but have a steeper learning curve.

Once you have downloaded an ISO from the [download page](https://pika-os.com/#editions), head to the [Installation Overview](/installation/overview).
