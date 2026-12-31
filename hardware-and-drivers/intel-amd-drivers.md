---
title: Intel & AMD Drivers — Open-Source Graphics Stack
published: true
---

# Intel & AMD Drivers — Open-Source Graphics Stack {#intel--amd-drivers--open-source-graphics-stack}

---

> ℹ️ **Overview:** PikaOS uses open-source Mesa drivers as the default for Intel and AMD GPUs, providing excellent performance and compatibility out of the box. The Driver Manager provides easy access to different driver profiles including stable releases and development versions.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Usage of Basic Profiles {#usage-of-basic-profiles}

Basic profiles cover the supported GPU families; choose the one matching your hardware.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### For AMD/Intel GPUs {#for-amdintel-gpus}

| Profile | Description | Use Case |
| :--- | :---: | :--- |
| **Mesa Stable** | Official Mesa release from Debian repositories | Production systems, maximum stability |
| **Mesa Git** | Development version from upstream Mesa | Testing cutting-edge features |

> 💡 **Tip:** All profiles default to the latest non-experimental drivers for optimal performance and compatibility.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### AMD-Specific Options {#amd-specific-options}

AMD GPU users have an additional option:

- Install **AMD's proprietary driver stack** directly through the Driver Manager
  - Provides access to AMD's latest encoding technologies (AMF)
  - Recommended for advanced users who need specific features

</div>

</div>