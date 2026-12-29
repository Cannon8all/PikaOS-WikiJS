---
title: "KBD Migration"
description: "PikaOS has migrated from Debian's console-data to KBD"
published: true
date: 2026-12-29T05:00:00.000Z
tags:
editor: markdown
dateCreated: 2026-12-29T05:00:00.000Z
---

# What's going on?

PikaOS has migrated from Debian's console-data to KBD

All Systems installed prior to [03/02/2026] must migrate by running the following:

## You must find the KBD name of your keymap

One way would be:

setxkbmap -query | grep layout

## Once your found your keymap name in KBD

run the following:

```
sudo rm -rf /etc/default/keyboard
sudo rm -rf /etc/vconsole.conf
sudo localectl set-keymap us
sudo apt install --fix-broken
sudo apt update
sudo apt install kbd kbd-data
pikman upgrade
sudo localectl set-keymap your_kbd_map_name
sudo update-initramfs -c -k all
```

## Then Reboot

# Why did PikaOS do this?

Debian’s console-data doesn’t just suck in theory, it actively breaks modern systems: it forced Debian to disable locale1, which in turn makes localectl non-functional and breaks anything that depends on it. That decision made it harder for the PikaOS installer to change keymaps under Wayland, and it outright broke Niri’s automatic keymap detection because locale1 simply isn’t there. On top of that, console-data uses its own weird keymap naming scheme that doesn’t match kbd, even though kbd is what basically everyone else in the Linux ecosystem uses.

# What do users gain from this?

- Installer now uses the keymap you select, and solves the encryption issue where your keymap would mismatch.

- Guides and scripts for Fedora and Arch that mess with keymaps will work under PikaOS.

- Niri and Hyprland will pick up the keymap you choose in the installer.
<!-- wiki-sync -->
