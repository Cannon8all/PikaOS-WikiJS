# Boot settings {#boot-settings}

---

**Boot from your PikaOS USB drive and load the installer.** This guide covers accessing the boot menu, the PikaOS boot menu, MSI-specific requirements, and troubleshooting boot issues. If you haven't created your install media yet, start with [Prepare USB](/installation/prepare-usb).

---

## Before You Boot {#before-you-boot}

**Your firmware must be configured before the system can boot the installer.** If you haven't done this yet, work through the [BIOS Checklist](/getting-started/bios-checklist) first:

- **Secure Boot** disabled
- **CSM/Legacy mode** disabled (UEFI only)
- **SATA operation** set to AHCI
- **Windows Fast Startup** disabled (dual-boot systems only)

> 💡 **Tip:** Boot menu and BIOS entry keys differ by manufacturer — see the key table in [Step 1](/installation/boot-settings#step-1-access-boot-menu-or-bios) below.

---

## Booting from Your USB Drive {#booting-from-your-usb-drive}

### Step 1: Access Boot Menu or BIOS {#step-1-access-boot-menu-or-bios}

**During system startup (immediately after powering on):**

1. **Watch for manufacturer logo** — this is when to start pressing keys
2. **Press boot menu key repeatedly** — don't wait, start early
3. **If no response**, restart and try BIOS entry key instead
4. **Navigate BIOS settings** if you need to modify boot configuration

*Expected result:* Either boot menu appears with USB option, or BIOS/UEFI interface loads.

**Boot menu and BIOS entry keys by manufacturer:**

| Brand | Boot Menu Key | BIOS Entry Key | Notes |
| :--- | :---: | :---: | :--- |
| **ASUS** | F8, F11 | Del, F2 | May require holding Shift during boot |
| **MSI** | F11 | Del, F2 | Enable BOOTX64 Mode for PikaOS — see [MSI Systems](/installation/boot-settings#important-information-for-msi-systems) |
| **Gigabyte** | F12 | Del | Easy BIOS option available on newer models |
| **Dell** | F12 | F2, F12 | Press F12 multiple times during startup |
| **HP** | F9, Esc | Esc, then F10 | May require Fn key combination |
| **Lenovo** | F12, Fn+F12 | F2, Enter | Novo button on some models |
| **Acer** | F12 | Del, F2 | May need to enable Boot Menu first |

> 💡 **Tip:** Watch for on-screen prompts during startup. Most systems display a brief message like "Press F12 for Boot Menu" when powering on.

---

### Step 2: Select Boot Device {#step-2-select-boot-device}

**From boot menu:**

- Use arrow keys to navigate options
- Look for entry containing "USB", your drive brand name, or "UEFI: [Drive Name]"
- Press **Enter** to select

*Expected result:* PikaOS bird logo appears on screen.

> 💡 **Tip:** If you see Windows Boot Manager instead of USB options, Secure Boot may still be enabled or boot order needs adjustment in BIOS settings.

---

### Step 3: PikaOS Boot Menu {#step-3-pikaos-boot-menu}

**After successful USB boot detection:**

You'll see the PikaOS boot menu with bird logo featuring:

- **Install Distro to System** (default) — Full graphical installer
- **Try PikaOS without installing** — Live session for testing
- **Boot from hard drive** — Return to existing OS
- **Advanced options** — Kernel parameters, recovery modes

**Select "Install Distro to System"** and press Enter.

---

### Step 4: Installer Loads {#step-4-installer-loads}

The live environment takes a few minutes to load (5-15 minutes on slower hardware — don't interrupt the process). When the welcome screen appears, continue with the [Guided Installation](/installation/guided-install) guide.

---

## Important Information for MSI Systems {#important-information-for-msi-systems}

**MSI motherboards and laptops require special configuration** to boot PikaOS installer properly:

### MSI-Specific Boot Procedure {#msi-specific-boot-procedure}

1. Access BIOS/UEFI settings during startup (press Del or F2)
2. Navigate to **Advanced Mode** → **Boot settings**
3. Enable **BOOTX64 Mode (MSI Compatibility Mode)**
4. Save changes and reboot with USB inserted
5. Select USB from boot menu when prompted

![BOOTX64 Mode (MSI Compatibility Mode) in Advanced Boot Options](/partitioning-images/partitioning7.png)

> 💡 **Tip:** This setting is specifically required for MSI hardware to properly recognize UEFI boot loaders. Without it, you may see "No bootable device" errors even with correct BIOS configuration.

---

## Troubleshooting Boot Issues {#troubleshooting-boot-issues}

### Issue: No bootable device found or black screen on USB boot {#issue-no-bootable-device-found-or-black-screen-on-usb-boot}

**Possible causes and solutions:**

| Cause                      | Solution                         |
|:-------------------------- |:-------------------------------- |
| **Secure Boot enabled**    | Disable in BIOS/UEFI settings  |
| **CSM/Legacy mode active** | Switch to UEFI-only mode       |
| **Wrong boot method**      | Try different USB writing tool |
| **Corrupted ISO**        | Re-download and verify checksum  |

> 💡 **Tip:** For MSI systems specifically, ensure BOOTX64 Mode is enabled in BIOS Advanced options.

---

### Issue: System boots to existing OS instead of USB {#issue-system-boots-to-existing-os-instead-of-usb}

**Causes and solutions:**

| Cause                              | Solution                                 |
|:---------------------------------- |:---------------------------------------- |
| **Boot order incorrect**           | Change BIOS boot priority, put USB first |
| **Fast Startup enabled (Windows)** | Disable in Windows power settings        |
| **Secure Boot interfering**        | Disable Secure Boot in BIOS              |
| **USB not detected as bootable**   | Re-write using different tool            |

**How to disable Windows Fast Startup:**

1. Open Control Panel → Power Options
2. Click "Choose what power buttons do"
3. Click "Change settings that are currently unavailable"
4. Uncheck "Turn on fast startup"
5. Save changes and perform complete shutdown

---

## Advanced Boot Parameters {#advanced-boot-parameters}

**For experienced users who need custom boot configurations:**

### How to Use Custom Parameters {#how-to-use-custom-parameters}

1. At PikaOS boot menu, press Tab or `e` to edit boot options
2. Locate line starting with linux or kernel
3. Add your parameter(s) at end of line (space-separated)
4. Press F10 or Ctrl+X to boot with modified parameters

> 💡 **Tip:** Boot parameters are temporary and only affect the current boot session. They don't modify installed system configuration.

---

## Related Guides {#related-guides}

* [**Prepare USB**](/installation/prepare-usb) — Write the ISO to a USB stick
* [**Guided Installation**](/installation/guided-install) — Automated partitioning with advanced options
* [**Post-Install Setup**](/installation/post-install) — Initial configuration after installation
* [**BIOS Checklist**](/getting-started/bios-checklist) — Configure BIOS settings before installation
* [**Common Troubleshooting Steps**](/common-faults/common-troubleshooting-steps) — Comprehensive troubleshooting guide