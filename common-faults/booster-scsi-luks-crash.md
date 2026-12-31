---
title: Booster and SCSI LUKS Crash
published: true
---

# Booster and SCSI LUKS Crash {#booster-and-scsi-luks-crash}

Fixes the boot crash caused by SCSI/USB devices during LUKS unlock.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Problem {#problem}

**Booster initramfs crashes** when attempting to unlock a LUKS encrypted drive during boot.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Root Cause {#root-cause}

Some **Sketchy USB drives** report themselves as SCSI drives instead of USB flash drives in their firmware. This causes Booster to crash during the encryption unlocking process.

> ⚠️ **Warning:** This is typically caused by low-quality or counterfeit USB drives that misreport their hardware type.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Solution {#solution}

Remove the offending drive first, then rebuild the initramfs:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 1: Remove Problematic USB Drive {#step-1-remove-problematic-usb-drive}

Before booting, ensure you do **NOT** have any USB drives plugged in that may be incorrectly reporting as SCSI drives.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 2: Boot Normally {#step-2-boot-normally}

With the problematic drive removed, your system should boot normally and unlock the LUKS partition without issues.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Step 3: Identify Problematic Drive (Optional) {#step-3-identify-problematic-drive-optional}

If you need to identify which USB drive is causing the issue:

1. Boot with each USB drive individually
2. Check dmesg output for SCSI device detection:

```bash
dmesg | grep -i scsi
```

</div>

</div>