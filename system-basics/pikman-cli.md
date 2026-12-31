---
title: Pikman CLI - PikaOS Package Manager
published: true
---

# Pikman CLI - PikaOS Package Manager {#pikman-cli---pikaos-package-manager}

---

> 💡 **Overview:** Pikman is the unified command-line interface for managing packages, containers, and system updates in PikaOS. It provides a simple, consistent way to install software from multiple sources including native repositories, AUR, Fedora packages, and more.

**Quick Start:**

```bash
# Update package database
pikman update

# Search for applications
pikman search firefox

# Install an application
pikman install firefox

# Remove an application
pikman remove firefox

# Upgrade all packages
pikman upgrade
```

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Usage {#usage}

Pikman follows a simple command structure: `pikman <command> [options] [arguments]`

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Basic Commands {#basic-commands}

| Command      | Alias | Description                                                   |
|:------------ |:-----:|:------------------------------------------------------------- |
| `install, i` | `i`   | Install one or more packages                                  |
| `remove, r`  | `r`   | Remove an installed package                                   |
| `search, s`  | `s`   | Search for a package                                          |
| `show`       | None     | Show details for a package                                    |
| `unexport`   | None     | Unexport/Remove a program's desktop entry                     |
| `update`     | None     | Update the list of available packages                         |
| `upgrade`    | None     | Upgrade the system by installing/upgrading available packages |
| `upgrades`   | None     | List the available upgrades                                   |
| `help, h`    | `h`   | Shows a list of commands or help for one command              |

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Global Options {#global-options}

Use these flags to install packages from different distributions:

| Option            | Alias   | Description                                      |
|:----------------- |:-------:|:------------------------------------------------ |
| `--aur`           | None       | Install Arch packages (including from the AUR) | 
| `--fedora, --dnf` | `--dnf` | Install Fedora packages                          | 
| `--debian, --apt` | `--apt` | Install Debian packages                          | 
| `--ubuntu`        | None       | Install Ubuntu packages                          | 

**Example:**

```bash
# Install from AUR
pikman --aur install youtube-music

# Install from Fedora
pikman --fedora install vim
```

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Available Commands {#available-commands}

These are the commands you will reach for most often.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### pikman install: Install Packages {#pikman-install--install-packages}

Install one or more native PikaOS packages:

```bash
pikman install fish
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### pikman remove: Remove Packages {#pikman-remove--remove-packages}

Remove an installed package:

```bash
pikman remove fish
```

> ⚠️ **Warning:** Use `pikman purge` for a more thorough removal of an application and its dependencies.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### pikman search: Find Packages {#pikman-search--find-packages}

Search for available packages:

```bash
pikman search fish
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### pikman show: Package Details {#pikman-show--package-details}

Display detailed information about a package:

```bash
pikman show firefox
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### pikman upgrade: Upgrade System {#pikman-upgrade--upgrade-system}

Upgrade all installed packages to their latest versions:

```bash
pikman upgrade
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### System Updates {#system-updates}

For system-wide updates, use:

```bash
pikman update
```

> 💡 **Best Practice:** Schedule regular updates to keep your system secure and up-to-date with the latest packages.

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Native Application Management {#native-application-management}

Pikman can be used to search for, install, and remove native applications found in its optimized repository.

**Searching:**

To search for an application in the repository use the `search` command:

```bash
pikman search fish
```

**Installing:**

Once you have found the name of the application as it is listed in the repository, install it with the `install` command:

```bash
pikman install fish
```

> ✅ **Note:** Applications installed by Pikman in the CLI will automatically appear in your application launcher with no additional steps required.

**Removing:**

To remove a package, use the `remove` command:

```bash
pikman remove fish
```

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Container Management {#container-management}

Pikman allows you to install packages from other distributions using Global Options flags through an implementation of APX. This creates isolated containers for cross-distribution compatibility.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Creating Your First Container Package {#creating-your-first-container-package}

Initialize the container you wish to install a package from:

```bash
pikman --aur init
```

Pikman will initialize a new container by downloading the appropriate files and setting them within the APX application.

> 💡 **Tip:** Replace `--aur` with your preferred distribution flag (`--fedora`, `--debian`, etc.).

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Installing Your First Container Package {#installing-your-first-container-package}

Ensure you use the exact package name that your container's distribution uses:

```bash
pikman --aur install youtube-music
```

> ⚠️ **Warning:** If the installation fails, verify the exact package name in your target distribution. An incorrect name will cause the installation to fail.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Exporting to Application Launcher {#exporting-to-application-launcher}

Make container packages visible in your GUI application launcher:

```bash
pikman --aur export youtube-music
```

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Removing from Application Launcher {#removing-from-application-launcher}

Remove a package from the launcher without uninstalling it:

```bash
pikman --aur unexport youtube-music
```

> ℹ️ **Info:** Unexporting only removes the launcher entry, not the installed application. Use `remove` to uninstall from your system.

</div>

</div>