# PikaOS BIOS/UEFI Checklist Guide {#pikaos-biosuefi-checklist-guide}

---

**Before installing PikaOS, verify your UEFI/BIOS settings to ensure a smooth installation experience.** This comprehensive checklist covers the essential firmware configurations required for proper booting and hardware compatibility.

---

## Why Check BIOS Settings? {#why-check-bios-settings}

Proper BIOS configuration is critical for successful Linux installation:

- **Secure Boot:** Must be disabled for initial installation (can be enabled later with PikaOS Secure Boot setup)
- **CSM/Legacy Mode:** Should be disabled to use pure UEFI boot
- **Boot Order:** USB drive must be prioritized or boot menu accessed manually
- **Hardware Features:** Disable conflicting features that may interfere with Linux

> 💡 **Tip:** Take notes of your current BIOS settings before making changes. This allows you to revert if needed.

---

## Pre-Installation Checklist {#pre-installation-checklist}

### Required Settings Overview {#required-settings-overview}

| Setting | Recommended Value | Why This Matters |
| :--- | :---: | :--- |
| **Secure Boot** | Disabled | Required for initial install; can enable later with PikaOS Secure Boot setup |
| **CSM (Compatibility Support Module)** | Disabled | Pure UEFI boot is required for modern Linux systems |
| **Boot Mode** | UEFI Only | Legacy/BIOS mode not supported by default |
| **SATA Operation** | AHCI | Required for proper NVMe/SATA drive detection |

> ⚠️ **Warning:** Changing these settings may affect your existing operating system. Back up important data before proceeding.

---

## Step-by-Step Verification Guide {#step-by-step-verification-guide}

### Step 1: Enter BIOS/UEFI Settings {#step-1-enter-biosuefi-settings}

**Access Methods:**
- **Reboot your computer** and press the setup key repeatedly
- Common keys: F2, Del, F10, Esc, or F12 (varies by manufacturer)

*Expected result:* You'll see the BIOS/UEFI interface with various tabs.

---

### Step 2: Disable Secure Boot {#step-2-disable-secure-boot}

**Location varies by manufacturer:**

| Manufacturer | Menu Path |
| :--- | :--- |
| **ASUS** | Security → Secure Boot Control → Disabled |
| **MSI** | Settings → Advanced → Windows OS Configuration → Disable UEFI Secure Boot |
| **Gigabyte** | BIOS → Secure Boot → Enabled → Set as "Other OS" or Disabled |
| **Dell** | System Configuration → BIOS Settings → Secure Boot → Disabled |
| **HP** | Security → Secure Boot Configuration → Disabled |

*Expected result:* Secure Boot status shows "**Disabled**" after changes.

> 💡 **Tip:** If you can't find Secure Boot settings, check under "Security," "Boot," or "Authentication" tabs.

---

### Step 3: Disable CSM/Legacy Support {#step-3-disable-csmlegacy-support}

**Location varies by manufacturer:**

| Manufacturer | Menu Path |
| :--- | :--- |
| **ASUS** | Boot → CSM (Compatibility Support Module) → Disabled |
| **MSI** | Settings → Advanced → Boot → CSM Support → Disabled |
| **Gigabyte** | BIOS → Boot → CSM Support → Disabled |
| **Dell** | System Configuration → Boot Sequence → UEFI Only |
| **Lenovo** | Startup → UEFI/Legacy Boot → UEFI Only |

*Expected result:* Boot mode shows "**UEFI**" not "Legacy" or "CSM".

> 💡 **Tip:** CSM may be labeled as "Legacy Support," "Boot Mode Compatibility," or similar.

---

### Step 4: Verify SATA Operation Mode {#step-4-verify-sata-operation-mode}

**Location varies by manufacturer:**

| Manufacturer | Menu Path |
| :--- | :--- |
| **ASUS** | Advanced → SATA Configuration → AHCI Mode |
| **MSI** | Settings → Advanced → Storage Configuration → AHCI |
| **Gigabyte** | Chipset → SATA Configuration → AHCI |
| **Dell** | System Configuration → Drive Configuration → AHCI |

*Expected result:* SATA mode shows "**AHCI**" not "RAID" or "IDE".

> ⚠️ **Warning:** Changing from RAID to AHCI may prevent Windows from booting on dual-boot systems. Ensure you have recovery media ready.

---

### Step 5: Set Boot Priority {#step-5-set-boot-priority}

**Access Boot Menu:**
- Press F12, Esc, or dedicated boot menu key during startup
- Select your USB drive from the list

*Expected result:* System boots to PikaOS installer instead of existing OS.

> 💡 **Tip:** If you're unsure which key to press, watch for on-screen prompts during boot (e.g., "Press F12 for Boot Menu").

---

## Advanced Settings (Optional) {#advanced-settings-optional}

### For Gaming Laptops with Hybrid Graphics {#for-gaming-laptops-with-hybrid-graphics}

| Setting | Recommended Value | Notes |
| :--- | :---: | :--- |
| **Hybrid Mode** | Disabled | Use dedicated GPU only during install |
| **Discrete Graphics** | Enabled | Ensures NVIDIA/AMD card is primary |

### For AMD Ryzen Systems {#for-amd-ryzen-systems}

| Setting | Recommended Value | Notes |
| :--- | :---: | :--- |
| **SVM Mode** | Enabled | Required for virtualization features |
| **Secure Boot Keys** | Clear All (if needed) | Only if you encounter key issues later |

### For Intel Systems (11th Gen+) {#for-intel-systems-11th-gen}

| Setting | Recommended Value | Notes |
| :--- | :---: | :--- |
| **VT-d** | Enabled | Required for virtualization and some hardware features |
| **CFG Lock** | Disabled | May be required by some Linux kernels |

> 💡 **Tip:** These advanced settings are optional but recommended for optimal performance on specific hardware configurations.

---

## Common Issues & Solutions {#common-issues--solutions}

### Issue: Can't Access BIOS/UEFI? {#issue-cant-access-biosuefi}

**Solution:** Shut down completely (not restart), then power on while tapping setup key repeatedly. For Windows Fast Startup, hold Shift while clicking "Shut down" in Windows.

### Issue: Secure Boot Won't Disable? {#issue-secure-boot-wont-disable}

**Solution:** Some systems require a password first or have locked settings. Check manufacturer documentation for unlocking procedures. Try clearing CMOS jumper if available.

### Issue: USB Drive Not Detected? {#issue-usb-drive-not-detected}

**Solution:** Ensure the ISO was written correctly using a supported tool — see [Prepare USB](/installation/prepare-usb). For boot-time problems such as "No bootable device" errors or black screens, see [Boot settings — Troubleshooting](/installation/boot-settings#troubleshooting-boot-issues).

### Issue: Installation Hangs After Boot Menu Selection? {#issue-installation-hangs-after-boot-menu-selection}

**Solution:** Re-check SATA mode (must be AHCI). Some systems need nomodeset kernel parameter added to boot options. See [Boot settings](/installation/boot-settings) for more details.

---

## Manufacturer-Specific Quick Reference {#manufacturer-specific-quick-reference}

| Brand | Boot Menu Key | BIOS Entry Key | Notes |
| :--- | :---: | :---: | :--- |
| **ASUS** | F8, F11 | Del, F2 | May require holding Shift during boot |
| **MSI** | F11 | Del, F2 | Enable BOOTX64 Mode for PikaOS — see [Boot settings](/installation/boot-settings#important-information-for-msi-systems) |
| **Gigabyte** | F12 | Del | Easy BIOS option available on newer models |
| **Dell** | F12 | F2, F12 | Press F12 multiple times during startup |
| **HP** | F9, Esc | Esc, then F10 | May require Fn key combination |
| **Lenovo** | F12, Fn+F12 | F2, Enter | Novo button on some models |
| **Acer** | F12 | Del, F2 | May need to enable Boot Menu first |

### Notes by Manufacturer {#notes-by-manufacturer}

#### ASUS Systems {#asus-systems}

- May require disabling "Fast Boot" in BIOS
- Some models need "Secure Boot Control" explicitly set to "Other OS"
- Use F8 or F11 for boot menu access

#### Dell Systems {#dell-systems}

- Press F12 multiple times immediately after power-on
- Some business models have additional security settings that may block USB boot
- Check "Boot Sequence" in BIOS for UEFI/Legacy options

#### HP Systems {#hp-systems}

- May require Esc key first, then F10 for BIOS
- Some models have "Secure Boot" under Security tab
- Try both F9 and F12 for boot menu access

#### Lenovo Systems {#lenovo-systems}

- Novo button (physical button on side) provides direct boot menu
- F2 or Enter to enter BIOS settings
- May need to enable "Boot from USB" in Startup tab

---

## After Installation: Re-enabling Secure Boot {#after-installation-re-enabling-secure-boot}

Once PikaOS is installed and configured with Secure Boot support:

1. Return to BIOS/UEFI settings
2. Enable Secure Boot
3. Leave keys at default (Microsoft + PikaOS)
4. Save and reboot

See [Secure Boot Setup Guide](/guides/secure-boot) for detailed post-installation configuration.

> 💡 **Tip:** You don't need to disable Secure Boot again after initial setup. PikaOS handles updates automatically once configured.

---

## Related Guides {#related-guides}

* [**Installation Overview**](/installation/overview) — Complete installation methods and options
* [**Guided Installation**](/installation/guided-install) — Step-by-step automated partitioning guide
* [**Secure Boot Setup Guide**](/guides/secure-boot) — Post-installation secure boot configuration
