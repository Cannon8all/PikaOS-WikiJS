---
title: "Pikman GUI: Package Manager Interface"
published: true
---

# Pikman GUI: Package Manager Interface {#pikman-gui--package-manager-interface}

---

> 💡 **Overview:** The Pikman GUI provides a visual interface for managing packages from multiple sources including native APT repositories, Flatpak remotes, and cross-distribution containers. It shows available updates, manages third-party repositories, and simplifies package operations through an intuitive graphical interface.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Main Updates Page {#main-updates-page}

The main page displays:

- **Update counts** from each package manager
- **Sum total** of all available updates
- **Commit button** in the bottom-right corner to install all selected updates at once

![The main updates page of the Pikman Update Manager](/pikman-update-manager-main-updates-page.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Native Updates (APT) {#native-updates-apt}

Pikman keeps your base system current with plain APT updates.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Overview {#overview}

This section shows a list of packages with upgrades available. Each row provides:

| Information | Description |
| :--- | :--- |
| **Currently installed version** | The version currently on your system |
| **New version** | The version you will receive, highlighted in the difference column |
| **Package Architecture** | The CPU architecture (amd64, i386, etc.) |

At the end of each row is a checkbox that marks the package for upgrade. Packages are selected by default.

![The native updates list](/pikman-native-update-page.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Description Tab {#description-tab}

Click on any row to expand it and reveal:

- Full package description
- Detailed functionality information

![The expanded package description](/pikman-native-update-page-description.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Additional Info Tab {#additional-info-tab}

View additional metadata:

| Field | Description |
| :--- | :--- |
| **Maintainer/Developer** | Name of the package maintainer |
| **Download Size** | Network bandwidth required |
| **Installed Size** | Disk space used after installation |

![The additional info tab](/pikman-native-update-page-commit.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Download URIs Tab {#download-uris-tab}

Shows the exact repository sources where packages are hosted.

![The download URIs tab](/pikman-native-update-page-info.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Transaction Window {#transaction-window}

The **Commit** page displays:

- All selected packages for upgrade
- Detailed transaction information
- Final confirmation before applying changes

![The transaction window before committing](/pikman-native-update-page-url.png)

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Flatpak Updates {#flatpak-updates}

Flatpak apps update separately from the base system.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Overview {#overview-1}

Similar to the native APT section, but includes additional fields:

| Information | Description |
| :--- | :--- |
| **Remote Name** | The Flatpak remote repository name |
| **Application ID** | Unique identifier for the application |
| **Version** | Current and available versions |
| **Branch** | Installation branch (e.g., stable, unstable) |

![The Flatpak updates page](/pikman-flatpak-update-page.png)

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Repository Management {#repository-management}

Manage the software sources Pikman and the system use here.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### APT Settings {#apt-settings}

The **APT Settings** page lets you set a mirror URL for the PikaOS repositories, manage 3rd-party APT sources (add, edit, delete), and toggle automatic update checking:

![The APT settings page](/pikman-apt-settings.png)

The **Edit Selected Repository** page lets you change the same values as the Add page:

![The edit repository page](/pikman-apt-settings-edit.png)

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Flatpak Remotes {#flatpak-remotes}

![The Flatpak settings page listing installed remotes](/pikman-flatpak-settings.png)

#### Add Remote by URL {#add-remote-by-url}

Add a new Flatpak remote repository:

1. Enter the URL of `.flatpakrepo` file
2. Choose installation target: User or System
3. Click **Add** to confirm

![Adding a remote by URL](/pikman-flatpak-settings-add-url0.png)

#### Add Remote by File {#add-remote-by-file}

Provide a path to an existing Flatpak configuration file:

- Type the path manually, or press **Browse** to select a file
- Supports `.flatpakref` and `.flatpakrepo` files

![Adding a remote by flatpakref file](/pikman-flatpak-settings-add-flatref.png)

#### Installation Target Options {#installation-target-options}

Same as "Add remote by URL":

| Option | Description |
| :--- | :--- |
| **User** | User-specific installation (portable across reinstalls) |
| **System** | System-wide installation (shared among all users) |

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Best Practices {#best-practices}

- Keep automatic update checking enabled for security patches
- Only add trusted third-party repositories
- Regularly review and remove unused remotes
- Document custom mirrors for system restoration

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Troubleshooting {#troubleshooting}

If updates misbehave, these fixes cover the common cases.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### No updates available {#no-updates-available}

**Possible causes:**

- All packages are already up to date
- Internet connection issues preventing repository sync
- Repository servers experiencing downtime

**Solution:** Click the refresh/sync button in the top toolbar.

</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Update commit fails {#update-commit-fails}

**Common errors and fixes:**

| Error | Cause | Solution |
| :--- | :---: | :--- |
| **Dependency conflict** | Package conflicts with existing software | Review dependencies, consider manual resolution via terminal |
| **Download failed** | Network interruption or server issue | Retry the operation; check network connection |
| **Disk space insufficient** | Not enough free storage | Clean up disk space or expand partition |

</div>

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Next Steps {#next-steps}

After updating your packages:

1. **Review installed updates:** Check what changed in major packages
2. **Restart applications:** Some updates require application restarts
3. **Clean unused dependencies:** Run `pikman autoremove` periodically
4. **Consider Secure Boot:** Enable for enhanced security (optional)

See the [Complete System Basics Collection](/system-basics/pikman-cli) for everything you need to manage your PikaOS system.

</div>