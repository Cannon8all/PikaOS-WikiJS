# Which PikaOS ISO should I download? {#which-pikaos-iso-should-i-download}

Every ISO ships the same PikaOS: a Debian Sid base, a custom performance kernel, the latest Mesa and NVIDIA drivers, and the gaming stack. What changes is how much is on the disc and which desktops the installer offers.

## Full or minimal {#full-or-minimal}

Both ISOs install the same PikaOS. Pick the size that fits your situation.

|  | Full ISO | Minimal ISO |
| --- | --- | --- |
| Size | 6.7 GB | 1 GB |
| Installer | Graphical | Text |
| Live desktop to try first | Yes | No |
| Apps on the disc | Browsers, office suite, gaming apps, NVIDIA drivers | None; downloaded during install |
| Internet needed | No | Yes for a desktop, no for the base system |
| Desktops offered | Zoolander with Otter Shell, KDE Plasma | Zoolander with Otter Shell, KDE Plasma, or a base system only |
| Best for | Trying PikaOS first or installing offline | A small download with only the parts you choose |

:::info
Both ISOs work with NVIDIA cards. The installer detects the card and picks the driver: newer cards get the current open driver, older cards that need the 580 driver get it together with the LTS kernel. The live desktop on the Full ISO does the same. There is no separate Standard or NVIDIA ISO to choose.
:::

## Before you install {#before-you-install}

Both installers show a review screen before they format a drive or install anything.

- Install alongside: put PikaOS next to Windows or another Linux. The installer finds free space, or shrinks an NTFS, ext4 or Btrfs partition to make some, and tells you why when it can't. The other system's boot loader stays as it is. You need a UEFI PC and a GPT drive. See [Dual Boot with Windows](/installation/dual-boot-windows).
- First Setup: after a graphical install, First Setup opens on the first start. It creates your account, then offers drivers and extra apps. [PikaOS Welcome](/system-basics/pika-welcome) takes over from there.

## Pick a desktop environment {#pick-a-desktop-environment}

Two desktops come with the installer, and you can add others later. They all run on the same PikaOS base.

| Desktop | Style | Available | Notes |
| --- | --- | --- | --- |
| Zoolander with Otter Shell | Tiling, scrolling or floating windows | On the ISO, default | Bar, launcher, notifications and settings come from Otter Shell. Panels go where you want, colors follow your wallpaper, Lua config reloads on save. The tiling model is new if you come from a traditional desktop. |
| KDE Plasma | Traditional desktop | On the ISO | Familiar and highly adjustable, the most Windows-like option out of the box. A gentler choice if tiling feels like too much. |
| GNOME | Traditional desktop | Add after installing | Simple and distraction-free, the most MacOS-like option. |
| COSMIC | Tiling desktop (Rust) | Add after installing | Modern desktop with tiling, workspaces and room to grow. |
| Hyprland | Tiling compositor | Add after installing | Smooth animations, transparency and extensive theming. Requires comfort with config files. |
| Niri | Scrollable tiling compositor | Add after installing | Windows in an infinite horizontal strip, keyboard-first. Lightweight and preconfigured, but expect a learning curve. |
| Mango | Lightweight tiling compositor | Add after installing | For people who want little else on the screen. |

The desktops marked "add after installing" are packaged and configured for PikaOS too and update with the rest of the system, but the installer doesn't offer them.

Install Zoolander or KDE Plasma first, then open **Welcome** → **Setup** → **Switch desktop**. You see what will be installed before you agree. The new desktop starts after a restart, and the old one stays installed in case you want it back.

:::info
New to Linux? Start with a desktop that comes on the ISO: Zoolander with Otter Shell or KDE Plasma. The tiling options offer the most customization but have a steeper learning curve.
:::

For per-desktop detail, see the [Editions Guide](/getting-started/editions).

## Next step {#next-step}

Once you've downloaded an ISO from the [download page](https://pika-os.com/#editions), continue with [Preparing USB and Booting](/installation/prepare-usb-and-boot): verify the checksum, write the stick and boot the installer.

## Related pages {#related-pages}

| Page | What it covers |
| --- | --- |
| [Editions Guide](/getting-started/editions) | Desktop environments in detail |
| [BIOS Checklist](/getting-started/bios-checklist) | Firmware settings before install |
| [Preparing USB and Booting](/installation/prepare-usb-and-boot) | Checksum verification, writing the ISO, booting |
| [Installation Overview](/installation/overview) | The whole install in order |