# Manual Dual Boot with Windows {#manual-dual-boot-with-windows}

---

> ⚠️ **Before you start:** Partitioning your disk carries a risk of data loss. **Back up your important files before proceeding.**

---

## Prepare Windows {#prepare-windows}

1. Open the **Windows Disk Partition Manager** (search for "Create and format hard disk partitions" in the Start menu).
2. **Right-click and shrink your C: volume**

   Free up space for PikaOS. Decide how much space you want to dedicate to PikaOS and shrink the volume by that amount.

   ![Shrinking the C: volume in Windows Disk Management](/windowspartmgr__edit_.png)
3. Close the partition manager and **shut down Windows**.
4. Boot into your **PikaOS live USB/medium**.

---

## Start the PikaOS Installer {#start-the-pikaos-installer}

### Required BIOS Settings {#required-bios-settings}

Before installing, make sure your BIOS/UEFI is configured correctly

Once set, boot into your PikaOS live medium.

1. From the live desktop, select **Install Distro to System**.
2. Choose your **language**, **keyboard layout**, and **timezone**.
3. When asked how to partition the drive, select **Manually Partition the Drive**.
4. Click **Open Disk Partitioning Utility** in the bottom-left corner.

---

## Partition the Disk {#partition-the-disk}

In the Disk Partitioner, right-click your **free space** (the space you freed up from Windows) and select **New** to create each of the following partitions, in order:

### EFI System Partition {#efi-system-partition}

- Size: `512 MiB`
- Filesystem: `EFI System Partition`

![Creating the EFI System Partition in the partitioner](/create_efi__edit_.png)

### Boot partition {#boot-partition}

- Size: `1024 MiB` (1 GB)
- Filesystem: ext4

![Creating the Boot partition](/create_boot__edit_.png)

### Root partition {#root-partition}

- Size: remaining free space (or leave some free space aside if you plan to add a separate Home partition)
- Filesystem: ext4

![Creating the Root partition](/addxfs__edit_.png)

### Home partition (optional) {#home-partition-optional}

- Size: e.g., `50 GB` or less (if you want a separate home partition)
- Filesystem: ext4

![The final partition layout before applying](/final_part_layout__edit_.png)

---

## Install PikaOS {#install-pikaos}

Click **Apply**. The installer will write files and install the bootloader.

In the post-install prompt, choose **Add Custom Entry** so rEFInd detects both systems:

![Choosing "Add Custom Entry" in the post-install prompt](/addcustomentry__edit_.png)

If you separated your Home partition, add the custom entry for it as well:

![Adding the custom entry for a separate Home partition](/addcustomentryhome__edit_.png)

When complete, reboot into your new system!

---

### Boot Order {#boot-order}

Make sure PikaOS appears in your boot menu (rEFInd handles this by default). You should see entries for:

- Windows Boot Manager
- PikaOS (your main bootloader)
- PikaOS `Secure Boot` (if you enabled it)

![The rEFInd boot menu showing both Windows and PikaOS entries](/refind_dualboot__edit_.png)

---

## Related Guides {#related-guides}

* [**Prepare USB**](/installation/prepare-usb) — Write the ISO to USB
* [**Boot settings**](/installation/boot-settings) — Configure BIOS/UEFI and boot the installer
* [**Secure Boot Setup Guide**](/guides/secure-boot) — Enable Secure Boot for enhanced security
* [**Common Troubleshooting Steps**](/common-faults/common-troubleshooting-steps) — Fix issues after installing
