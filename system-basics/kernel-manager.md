---
title: "Kernel Manager: PikaOS System Utility"
published: true
---

# Kernel Manager: PikaOS System Utility {#kernel-manager--pikaos-system-utility}

---

> ℹ️ **Overview:** The PikaOS Kernel Manager is a system utility that provides comprehensive information about your current kernel version, scheduling system, and available updates. It also displays the latest stable kernel version and allows easy switching between kernels and schedulers for performance tuning or hardware compatibility.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Main Page {#main-page}

![The PikaOS Kernel Manager main page](/kernel-manager-main-page.png)

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Version Information {#version-information}

| Display Element           | Description                                                         | Status Indicator                      |
|:------------------------- |:-------------------------------------------------------------------:|:------------------------------------- |
| **Latest Stable Version** | Most recent stable kernel available (e.g., 6.15.3)                  | Green when matching, Red when older   |
| **Running Version**       | Currently installed kernel version (e.g., 6.15)                     | Green when current, Red when outdated |
| **Running Kernel**        | Full kernel identifier with OS-specific build (e.g., 6.15.0-pikaos) | Always displayed                      |
| **Running Sched**         | Active scheduler framework (e.g., `sched_ext: lawd`)                | Always displayed                      |

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Kernel Version Page {#kernel-version-page}

This screen displays all available kernel packages that can be installed on PikaOS, including version details and installation status.

![The Kernel Version page with available kernel packages](/kernel-manager-kernel-version-page.png)

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Interface Elements {#interface-elements}

Each installed kernel is shown as an entry; this explains what its parts mean.

#### Kernel Package Entry Format {#kernel-package-entry-format}

Each kernel version shows:

```
Version Label (e.g., PikaOS Linux Kernel 6.15.0)
Version & Build Identifier (e.g., 6.15.0-10|pika8)
Package Name (e.g., linux-image-6.15.0-pikaos)
Status Indicator (✔)
✔ installed → Currently running kernel (e.g., 6.15.0-rc5)
✔ (without label) → Available for installation
```

**Breakdown:**

- **Version Label:** PikaOS Linux Kernel 6.15.0
- **Version & Build:** `6.15.0-10|pika8` (version-build format)
- **Package Name:** `linux-image-6.15.0-pikaos` (installable via package manager)
- **Status Indicator:** ✔ (available for installation)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Status Indicators {#status-indicators}

| Symbol             | Meaning          | Description                   |
|:------------------ |:----------------:|:----------------------------- |
| **✔ installed**    | Bold/highlighted | Currently running kernel      |
| **✔** (standalone) | Available        | Ready to install              |
| *No indicator*     | None             | Not available in repositories |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Kernel Types {#kernel-types}

| Type                   | Examples                           | Use Case                                 |
|:---------------------- |:----------------------------------:|:---------------------------------------- |
| **Stable Kernels**     | 6.14.5, 6.15.0 (non-"rc" versions) | Production systems, maximum stability    |
| **Testing/RC Kernels** | 6.15.0-rc5, 6.15.0-rc6             | Testing new features, development builds |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Usage Recommendations {#usage-recommendations}

| Goal                              | Recommendation                                                 |
|:--------------------------------- |:-------------------------------------------------------------- |
| **Stability**                     | Choose stable kernels (e.g., `6.15.0`) for production systems  |
| **Features**                      | Test RC kernels (e.g., `6.15.0-rc6`) for cutting-edge features |
| **Compatibility Troubleshooting** | Use older kernels (e.g., `6.14.7`) for legacy support          |
| **Installation**                  | Click any entry with ✔ to initiate installation                |

> ⚠️ **Warning:** RC kernels may offer newer features but could be less stable than release versions.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## SCX Scheduler Page {#scx-scheduler-page}

This screen allows configuration of the Sched-Ext (SCX) scheduler, which replaces the default Linux kernel scheduler for optimized performance.

![The SCX Scheduler configuration page](/kernel-manager-scx-page.png)

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Current Scheduler Status {#current-scheduler-status}

Displays the active scheduler: `sched_ext: lavd`

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Scheduler Selection Options {#scheduler-selection-options}

| Option                                 | Description                              |
|:-------------------------------------- |:---------------------------------------- |
| **Disable SCX**                      | Revert to default Linux BORE scheduler |
| **Enable SCX with Custom Scheduler** | Use extended scheduler framework         |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Scheduler Mode Selection {#scheduler-mode-selection}

When a scheduler is selected, the interface displays:

- **Default Modes:** Automatically populate and overwrite Scheduler Flags
- **Example Profiles for `BPF-LAND`:**

| Profile             | Description                                                                                                        | Optimization Target |
|:------------------- |:------------------------------------------------------------------------------------------------------------------:|:------------------- |
| **Multimedia Mode** | Optimized for audio processing and multimedia applications                                                         | Media workloads     |
| **Gaming Mode**     | Prioritizes P-cores on Intel CPUs<br>Optimizes Ryzen X3D cache-dense CCDs<br>General high-performance tuning | Gaming performance  |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Scheduler Flags {#scheduler-flags}

Displays active tuning flags (e.g., `m performance`) for fine-grained control.

> 💡 **Tip:** Gaming Mode is recommended for gaming workloads on systems with hybrid CPU architectures (Intel P-cores/E-cores or AMD Ryzen X3D).

</div>

</div>