# PikaOS Additions - System Enhancements & Packages {#pikaos-additions--system-enhancements--packages}

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## System Tools & Performance {#system-tools--performance}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### System Tools & Utilities {#system-tools--utilities}


PikaOS ships extra system tools beyond stock Debian; these cover the main ones.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### NVIDIA Optimus Support {#nvidia-optimus-support}


| Tool | Purpose | Usage Context |
| :--- | :--- | :---: |
| **`prime-run`** | CLI wrapper to enable Optimus for command-line applications | Run specific apps on dedicated GPU without full session switch |
| **GPU Selector (KDE Plasma)** | GUI tool for selecting active GPU in multi-GPU systems | KDE Plasma desktop environments with hybrid graphics |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### CPU Scheduler & Performance {#cpu-scheduler--performance}


- **scx**: Scalable Linux CPU scheduler included by default
- **`ananicy-cpp`**: Automatic process priority tuning for better responsiveness
- **PikaOS Kernel Manager**: GUI interface to change SCX schedulers and kernel parameters

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Packages & Repositories {#packages--repositories}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Gaming & Multimedia Packages {#gaming--multimedia-packages}


Meta-packages pull in gaming and multimedia stacks in one command.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Meta-Packages Available {#meta-packages-available}


| Package | Contents | Use Case |
| :--- | :--- | :---: |
| **`pika-hhd-meta`** | Gamescope-session, inputplumber | Handheld gaming optimization (Steam Deck-style experience) |
| **`pika-gaming-meta`** | pika-multimedia-meta, Wine Staging, Steam, Lutris, and more | Complete gaming suite installation |
| **`pika-multimedia-meta`** | All codecs, GStreamer, VAAPI, VDPAU (64-bit & 32-bit) | Hardware-accelerated media playback across architectures |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Developer Tools & Repositories {#developer-tools--repositories}


- **OBS GameCapture**: Enhanced screen recording for gaming content
- **multiatium**: Multi-monitor AMD display management tools
- **Vulkan Switcher Wrappers (AMD GPUs)**: Simplify Vulkan API selection for different games

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Laptop & Legacy Hardware {#laptop--legacy-hardware}

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Laptop Hardware Management {#laptop-hardware-management}


Device-specific packages for enhanced laptop functionality:

| Tool | Vendor/Function | Description |
| :--- | :--- | :---: |
| **lact** | General | AMD GPU temperature and fan control daemon |
| **asusctl** | ASUS | ASUS laptop hardware management (RGB, fans, power modes) |
| **supergfxctl** | Intel/AMD | Switchable graphics management for hybrid laptops |
| **corectrl** | General | Hardware sensor monitoring and fan curve control |
| **`nvidia-dlss-switcher`** | NVIDIA | Quick DLSS feature toggling without game restart |
| **xone / xpadneo** | Xbox Controllers | Enhanced Xbox controller support with custom mappings |

> 💡 **Tip:** Most device-specific tools are auto-detected and installed via the PikaOS Device Manager during initial setup.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Legacy Compatibility Package {#legacy-compatibility-package}


Legacy compatibility packages keep older hardware and software working.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### AMDGPU Backlight Blacklist (Optional) {#amdgpu-backlight-blacklist-optional}


| Feature | Details |
| :--- | :---: |
| **Package Name** | `amdgpu-backlight-blacklist` |
| **Purpose** | Fixes brightness controls on specific Lenovo AMD laptops |
| **Side Effect** | Breaks brightness controls on 99% of AMD laptops |
| **Recommendation** | Install only if experiencing backlight issues on supported Lenovo models |

> ⚠️ **Warning:** This package is not recommended for general use. Only install if you have confirmed compatibility issues with your specific Lenovo AMD laptop model.

</div>

</div>
