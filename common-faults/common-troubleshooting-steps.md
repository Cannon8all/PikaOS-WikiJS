A collection of fixes for the most frequently reported PikaOS issues: failed updates, broken display managers, keyboard problems, and being locked out of a graphical session.

# Using PikaOS Paste for Logs {#using-pikaos-paste-for-logs}

When asking for help in the Discord, avoid pasting lengthy logs, terminal output, or command results directly into chat. This clutters the channel and makes issues harder to read and track.

**Instead, use _`PikaOS Paste`_**:

[`paste.pika-os.com`](https://paste.pika-os.com/)

## How to Use `PikaOS Paste` {#how-to-use-pikaos-paste}

1. **Copy your log output**  

   Copy the full output you want to share (e.g., result of `pikman upgrade`, a log file, or config file).

2. **Paste and configure**  

   Go to [`paste.pika-os.com`](https://paste.pika-os.com/) and paste the content into the box:

   - Optionally select a language/syntax (log, bash, etc.)
   - Choose an expiry time
   - Add a password if you want it protected

3. **Share the link**  

   Click **Create encrypted paste** and copy the generated link to post in your Discord channel, along with a short description of the problem.

> 💡 **Tip:** This keeps channels readable and makes it easier for helpers to review full logs and diagnose issues faster.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">1</span> Access Terminal via TTY {#access-terminal-via-tty}

**Linux provides virtual terminals (TTYs) separate from your graphical login screen.**

### How to Access a TTY {#how-to-access-a-tty}

- Press **Ctrl+Alt+F1** (or F1–F6) to switch to a TTY
- Most function keys F1–F6 are mapped to a TTY; your graphical session usually lives on F7 (or F1, depending on setup)
- Log in with your normal username and password

You can now troubleshoot from the terminal.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">2</span> Troubleshooting Black Screen Boot {#troubleshooting-black-screen-boot}

**Use this method when you can't get a graphical session and can't drop into a TTY.**

### Option A: Boot Older Kernel {#option-a-boot-older-kernel}

1. At the **rEFInd bootloader**, press **Tab**
2. Select an older kernel from the list
3. If the system boots normally, the issue is likely with your newest kernel

### Option B: Boot to Runlevel 3 Terminal {#option-b-boot-to-runlevel-3-terminal}

If booting an older kernel doesn't help:

1. At the rEFInd bootloader, press **Tab** twice (reveals full boot command line)
2. Move cursor to end of the line
3. Add a space, then type 3
4. Press **Enter**

This boots you into a terminal (runlevel 3) for further troubleshooting.

### Option C: Chroot from Live ISO {#option-c-chroot-from-live-iso}

If neither option works, you can still reach your installed system by chrooting from a live ISO:

[Chrooting from a Live ISO in PikaOS](/guides/chrooting-from-a-live-iso)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">3</span> Legacy NVIDIA Cards (10 Series and Earlier) {#legacy-nvidia-cards-10-series-and-earlier}

**If you have bluescreen or greeter issues with older NVIDIA cards:**

### If You Get a Bluescreen {#if-you-get-a-bluescreen}

1. Press **Tab** in the rEFInd bootloader
2. Launch into an older kernel
3. Proceed to terminal commands below

### If You're Stuck at the Greeter {#if-youre-stuck-at-the-greeter}

1. Press **Ctrl+Alt+F3** to start a TTY terminal
2. Log in and proceed with commands below:

```bash
pikman i pika-nvidia-driver kernel-pika-kernel
```

After logging back in, you can remove the faulty or unsupported kernel using the PikaOS Kernel Manager if needed.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">4</span> Greeter (Login Manager) Issues {#greeter-login-manager-issues}

**If your greeter fails to start or behaves incorrectly:**

Reconfigure it from a TTY:

```
sudo dpkg-reconfigure otter-greeter
```

Replace `otter-greeter` with the package name of whichever greeter/display manager you have installed and want to use.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">5</span> Keyboard Layout Problems {#keyboard-layout-problems}

**To reconfigure your keyboard layout system-wide:**

```
sudo dpkg-reconfigure kbd-data
sudo dpkg --configure -a
pikman upgrade
```

> ⚠️ **Note:** If you can't type at all (not even at login manager or in TTY), use [Troubleshooting Black Screen Boot](#troubleshooting-black-screen-boot) to get into a terminal first, then run the commands above.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">6</span> Keyboard Input Failure at Login Screen {#keyboard-input-failure-at-login-screen}

**If your keyboard input isn't recognized specifically in `otter-greeter` (but works elsewhere):**

### Step 1: Switch to TTY {#step-1-switch-to-tty}

Press **Ctrl+Alt+F1** to switch to a TTY.

### Step 2: Edit `Otter-Greeter` Configuration {#step-2-edit-otter-greeter-configuration}

```
sudo nano /etc/otter-shell/otter-greeter/otter-greeter-hyprland.lua
```

### Step 3: Add or Edit Keyboard Layout Line {#step-3-add-or-edit-keyboard-layout-line}

Add (or edit) this line in the otter-greeter Hyprland config:

```
kb_layout = "gb",
```

Replace gb with your required keyboard layout code (e.g., us, de, fr).

### Step 4: Save and Reboot {#step-4-save-and-reboot}

- Press **Ctrl+O**, then **Enter** to save
- Press **Ctrl+X** to exit nano
- Reboot or restart the greeter service

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">7</span> AMD GPU KWin Crashes (RX 7000/9000 Series) {#amd-gpu-kwin-crashes-rx-70009000-series}

On some newer AMD graphics cards (such as Radeon RX 9070), KWin (Wayland) can repeatedly crash or fail to initialize, often accompanied by `Unsupported screen format RA24` errors in logs.

A temporary workaround (forcing a software cursor) is available until an upstream fix lands:

[KWin Bug: Unsupported Screen Format RA24 (AMD GPUs)](/common-faults/kwin-ra24-freezing)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">8</span> Bluescreen on Boot {#bluescreen-on-boot}

**If you get stuck at a bluescreen:**

1. Press **Tab** in the rEFInd bootloader
2. Select an older kernel or try safe mode

If that fails, follow [Troubleshooting Black Screen Boot](#troubleshooting-black-screen-boot) to get terminal access for further troubleshooting.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">9</span> Reinstall rEFInd After a BIOS Update {#reinstall-refind-after-a-bios-update}

BIOS updates can sometimes clear the NVRAM entries, which removes rEFInd from the boot menu. To reinstall it, run:

```bash
sudo refind-install
```

> ℹ️ **Note:** If you can't boot into your installed system, chroot from a live ISO first: [Chrooting from a Live ISO](/guides/chrooting-from-a-live-iso)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## <span style="background:#ffde34; color:#16181d; border-radius:6px; padding:2px 8px; font-weight:800; font-size:13px; vertical-align:middle; display:inline-flex; align-items:center; justify-content:center; min-width:18px; margin-right:8px;">10</span> Restore supergfxctl to Default {#restore-supergfxctl-to-default}

If `supergfxctl` was set to a mode your GPU does not support, the graphics stack may fail to start correctly. Restore it to the default hybrid mode:

### Option 1: From a TTY {#option-1-from-a-tty}

```bash
supergfxctl --mode Hybrid
```

### Option 2: Edit the config directly {#option-2-edit-the-config-directly}

```bash
sudo nano /etc/supergfxd.conf
```

Set the mode to `Hybrid`, then save with **Ctrl+O** and exit with **Ctrl+X**.

### Additional Support {#additional-support}

You can always ask for further advice on the [`PikaOS Discord`](https://discord.gg/Ky4tUXkMZE).

</div>
