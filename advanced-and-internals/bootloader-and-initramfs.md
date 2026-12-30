# Bootloader & Initramfs - System Internals {#bootloader--initramfs---system-internals}

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Boot Overview {#boot-overview}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Overview {#overview}


PikaOS uses a modern bootloader and initramfs setup that differs significantly from stock Debian. This document explains what changed, why it was done, and how it works internally.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Key Changes from Debian {#key-changes-from-debian}


Three components differ from stock Debian:

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## The Three Components {#the-three-components}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">1</span>
### Bootloader: rEFInd Instead of GRUB {#1-bootloader-refind-instead-of-grub}

</div>


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">2</span>
### Initramfs Generation: booster Instead of mkinitramfs {#2-initramfs-generation-booster-instead-of-mkinitramfs}

</div>


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

<div class="fault-head">

<span style="background:#ffde34; color:#16181d; border-radius:6px; padding:3px 8px; font-weight:800; font-size:13px; line-height:1; text-align:center;">3</span>
### Secure Boot Integration via Shim {#3-secure-boot-integration-via-shim}

</div>


</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Technical Details & Troubleshooting {#technical-details--troubleshooting}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Technical Details {#technical-details}


The details below matter when editing boot entries or partitions.

#### EFI System Partition Structure {#efi-system-partition-structure}

The `/boot/efi` partition typically contains:

```
/boot/efi/
├── BOOT/              # Microsoft fallback folder
│   └── bootx64.efi    # Shim bootloader (default entry)
├── refind/            # rEFInd in standard mode
│   ├── refind_x64.efi
│   └── drivers_x64/
└── BOOT.refind/       # Alternative fallback for shim
    └── refind_x64.efi
```

When Secure Boot is enabled:

- BIOS loads BOOT/bootx64.efi (shim)
- Shim verifies and loads the PikaOS-signed rEFInd
- rEFInd presents boot menu

#### Booster Initramfs Contents {#booster-initramfs-contents}

The booster-generated initramfs includes:

- Hardware detection scripts
- NVIDIA/Mesa/AMD driver modules (depending on your system)
- Root filesystem mounting logic
- PikaOS-specific initialization scripts
- Secure Boot verification if enabled

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Troubleshooting {#troubleshooting}


If the system misbehaves at boot, these fixes cover the known cases.

#### rEFInd not appearing with Secure Boot {#refind-not-appearing-with-secure-boot}

If you see "No bootable option found" with Secure Boot enabled:

1. Check that MOK is enrolled: `mokutil --sb-state`
2. If not, re-run `sudo pika-secureboot enable` and complete the enrollment
3. Reboot and verify shim loads correctly

#### Wrong kernel selected at boot {#wrong-kernel-selected-at-boot}

rEFInd should auto-detect kernels. If it's picking the wrong one:

1. Check `/boot/EFI/refind/settings.ini` for configuration options
2. Verify kernel versions with `uname -r`
3. Consider regenerating initramfs if modules don't match

#### Initramfs mounting issues {#initramfs-mounting-issues}

If your root partition won't mount after reboot:

1. Check boot logs with `journalctl -xb -p 3`
2. Verify filesystem type matches what's expected
3. Rebuild initramfs: `sudo booster-kernup --all`

</div>

</div>
