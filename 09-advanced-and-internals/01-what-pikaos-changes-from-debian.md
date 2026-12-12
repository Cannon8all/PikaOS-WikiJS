# What PikaOS Changes from Debian {#what-pikaos-changes-from-debian}

---

## Table of Contents {#table-of-contents}

- [Modifications](#modifications)
- [Related Guides](#related-guides)

---

## Modifications {#modifications}

- Debian console-data replaced with KBD (allows systemd-locale1 to be enabled)
- systemd configured with KBD support, libxkbcommon, and locale1 fixed.
- mkinitramfs replaced with booster.
- Blender built with CUDA, OptiX, HIP, HIPRT, OneAPI, and many more.
- PPD replaced with tuned.
- `OBS Studio` built with `Stream API Keys`, and [a few patches](https://git.pika-os.com/multimedia-packages/obs-studio/src/branch/main/patches/series).
- GNOME: replaced gnome-console with ptyxis.
- KDE: replaced kdepartitionmanager with `Gnome Disks`.
- Replaced Debian's kernel patches with CachyOS kernel patches.
- switcheroo patched with Jan's Patches and Nvidia vaapi driver patch.
- Debian's minimal hwdata replaced with full hwdata with -dev headers.
- grub replaced with refind.
- `software-properties-gtk3` replaced with the APT Settings Page in Pikman Update Manager.
- and many many more...

---

## Related Guides {#related-guides}

* [**Bootloader & Initramfs**](/09-advanced-and-internals/03-bootloader-and-initramfs) — System internals reference
* [**PikaOS Additions**](/09-advanced-and-internals/04-additions) — System enhancements & packages
* [**Wiki Home**](/README) — Complete PikaOS documentation hub
