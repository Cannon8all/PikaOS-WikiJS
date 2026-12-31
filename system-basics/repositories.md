---
title: "Repositories: PikaOS Package Sources"
published: true
---

# Repositories: PikaOS Package Sources {#repositories--pikaos-package-sources}

---

> ℹ️ **Overview:** PikaOS uses a multi-layered repository system optimized for performance and compatibility. Each repository serves a specific purpose, from base packages to specialized graphics/compute stacks and third-party integrations.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Base Repository (Nest) {#base-repository-nest}

The **Base Repository** is a custom compilation of Debian Sid packages with the following optimizations:

| Feature | Description |
| :--- | :--- |
| x86_64-v3 | Optimized for modern 64-bit AMD/Intel CPUs |
| LTO (Link-Time Optimization) | Improved performance through compiler optimization |
| O3 (Optimization Level 3) | Maximum compilation optimization |
| **ABI Compatibility** | Packages compiled against each other to prevent conflicts |

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Included Repositories {#included-repositories}

| Repository | Contents | Purpose |
| :--- | :---: | :--- |
| **Debian Sid (main)** | Core Debian packages | Stable base system packages |
| **Debian Sid (contrib)** | Community-maintained free software | Additional community packages |
| **Debian Sid (non-free)** | Proprietary firmware/drivers | Hardware support |
| **Debian Sid (non-free-firmware)** | Standalone firmware | Firmware for devices |
| **Debian Experimental** | Selected desktop environments | Cutting-edge DE packages |
| **DEB Multimedia** | Multimedia frameworks | Updated audio/video codecs |

</div>

> 💡 **Tip:** The DEB Multimedia repository provides up-to-date multimedia packages with full feature support, including FFmpeg with AMF and NVENC encoding, plus the latest GStreamer plugins.

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## GFX/Compute Repository (Raven/Pigeon) {#gfxcompute-repository-ravenpigeon}

The **GFX/Compute Repository** contains specialized stacks for graphics and compute workloads:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### AMD GPU Stack {#amd-gpu-stack}

| Component | Description |
| :--- | :--- |
| **Modified AMDGPU Stack** | Enables packages depending on amdgpu to install on modern Debian bases like PikaOS |
| AMF (1.5 branch) | AMF encoding for RDNA3 and newer GPUs |
| `AMF Legacy` (1.4 branch) | AMF encoding for RDNA2 and older GPUs |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Intel GPU Stack {#intel-gpu-stack}

| Component | Description |
| :--- | :--- |
| **Modified Intel Level Zero** | Enables OneAPI and other Intel compute frameworks on modern Debian bases |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Compute Frameworks {#compute-frameworks}

| Framework | Purpose | Includes |
| :--- | :---: | :--- |
| ROCm | AMD GPU compute platform | Full stack with versioning, dev packages, HIPRT for GPU compute |
| OneAPI | Intel GPU compute framework | Full stack with versioning, dev packages |
| CUDA | NVIDIA GPU compute platform | Full stack with versioning, dev packages |

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## 3rd-Party Sync Repository (Parrot) {#3rd-party-sync-repository-parrot}

The **3rd-Party Sync Repository** integrates popular applications from their official sources:

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Gaming & Communication {#gaming--communication}

| Application | Source | Notes |
| :--- | :---: | :--- |
| **Steam** | Official Valve/Steampowered repository | Latest Steam client |
| **Discord** | [palfrey/discord-apt](https://github.com/palfrey/discord-apt) | Stable and Canary builds |
| **xivlauncher** | [Maia Everett PPA](https://launchpad.net/~linneris/+archive/ubuntu/xivlauncher-core-stable) | Final Fantasy XIV launcher |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Productivity & Privacy {#productivity--privacy}

| Application | Source | Notes |
| :--- | :---: | :--- |
| **VS Code** | Official Microsoft repository | Visual Studio Code |
| **Brave** | Official Brave repository | Privacy-focused browser |
| **Floorp** | Official Floorp repository | Privacy-focused Firefox derivative |
| **Mullvad** | Official Mullvad repository | VPN client |
| **ProtonVPN** | Official Proton repository | VPN client |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Window Managers & Tools {#window-managers--tools}

| Application | Source | Notes |
| :--- | :---: | :--- |
| **WM Packages (OBS)** | [AvengeMedia OBS](https://download.opensuse.org/repositories/home:/AvengeMedia/Debian_13/) | Various window manager tools and utilities |

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Custom Repository (Cockatiel) {#custom-repository-cockatiel}

The **Custom Repository** contains:

- **PikaOS-maintained packages** from <https://git.pika-os.com/>
- **Latest versions** of critical applications not yet in upstream Debian

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Included Applications {#included-applications}

| Category | Packages |
| :--- | :--- |
| **Creation & Media** | OBS Studio, Blender, Lutris |
| **Graphics** | Mesa drivers, firmware, SOF firmware |
| **Overlay & Monitoring** | GOverlay, MangoHud |
| **Compatibility Layers** | Wine Staging |
| **Gaming Tools** | Gamescope |
| **Kernel** | Custom PikaOS kernels |

</div>

> 💡 **Tip:** This repository ensures you always have access to the latest versions of essential tools and cutting-edge features.

</div>