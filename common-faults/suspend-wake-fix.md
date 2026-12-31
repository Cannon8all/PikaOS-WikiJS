---
title: Suspend/Wake Up Fix Guide
published: true
---

# Suspend/Wake Up Fix Guide {#suspendwake-up-fix-guide}

Fix suspend/resume problems that leave the machine dark or stuck after wake.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

Your system may experience issues when suspending or waking up, including:

- **Immediate wake-up** after attempting to suspend
- **Failed resume** from suspend mode
- **Hardware not responding** after waking (USB devices, network, etc.)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

This is typically caused by **PCI device power management conflicts**. Certain hardware components may prevent proper suspension or cause issues during wake-up due to:

- Aggressive PCI Power Management settings
- Device driver incompatibilities with suspend/resume cycles
- BIOS/UEFI firmware limitations

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Solutions {#solutions}

Try the solutions in order; the first that matches your hardware usually wins.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Solution 1: Check Arch Linux Community Thread {#solution-1-check-arch-linux-community-thread}

Follow the detailed instructions in this **Arch Linux Forums** thread, particularly the solutions near the end:

[Arch Linux Suspend Issue - Forum Discussion](https://bbs.archlinux.org/viewtopic.php?id=271357)

This thread contains multiple community-suggested fixes for suspend/resume issues on various hardware configurations.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Solution 2: Prevent Immediate Wake from PCI Devices {#solution-2-prevent-immediate-wake-from-pci-devices}

If the first solution doesn't resolve your issue, try disabling wake triggers from specific PCI devices:

[AskUbuntu: Prevent Wake from PCI Devices](https://askubuntu.com/questions/148481/how-do-i-prevent-immediate-wake-up-from-suspend-and-or-hibernation-from-pci-devi)

This guide provides commands to identify and disable devices that may be preventing proper suspend behavior.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Solution 3: Common Fixes to Try {#solution-3-common-fixes-to-try}

Here are some general troubleshooting steps you can attempt:

**1. Check Current Wake Sources**

```
cat /proc/acpi/wakeup
```

This shows which devices are enabled to wake your system. Look for entries marked with `*enabled`.

**2. Disable Problematic Devices (Temporary)**

To disable a device that's causing wake issues:

```
sudo echo DEVICENAME | sudo tee /proc/acpi/wakeup
```

Replace DEVICENAME with the actual device identifier from the list above.

**3. Update BIOS/UEFI Firmware**

Check your motherboard or laptop manufacturer's website for firmware updates that may improve suspend/resume compatibility.

</div>

</div>