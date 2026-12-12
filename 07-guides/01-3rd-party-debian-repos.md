# 3rd-Party Debian Repositories Setup Guide {#3rd-party-debian-repositories-setup-guide}

---

## Table of Contents {#table-of-contents}

- [Problem Description](#problem-description)
  - [Root Cause](#root-cause)
- [Solution: Specify Valid Codename Manually](#solution-specify-valid-codename-manually)
  - [Modified Command Format](#modified-command-format)
  - [General Pattern for Other Repositories](#general-pattern-for-other-repositories)
- [Important Considerations](#important-considerations)
  - [Security & Compatibility](#security--compatibility)
  - [When NOT to Use This Method](#when-not-to-use-this-method)
- [Related Guides](#related-guides)

---

PikaOS is based on Debian, but some 3rd-party repositories may fail to install correctly due to codename mismatches. This guide explains how to manually specify valid Debian codenames.

---

## Problem Description {#problem-description}

You've added a 3rd-party repository for an application, but the installation fails or reports invalid distribution names.

### Root Cause {#root-cause}

Many 3rd-party applications provide automated setup scripts that attempt to detect your distribution:

```bash
curl -1sLf
'https://dl.cloudsmith.io/public/coolercontrol/coolercontrol/setup.deb.sh'
| sudo -E bash
```

**The Issue:** These scripts expect standard Debian codenames like sid or trixie, but on PikaOS they receive pika which is **not a valid Debian distribution name**. This causes repository setup to fail unless the 3rd-party repo has created a specific `Pika` branch (which is uncommon).

---

## Solution: Specify Valid Codename Manually {#solution-specify-valid-codename-manually}

Manually provide a valid Debian codename when running the installation script. Use either:
- trixie (Debian testing) - Recommended for stability
- sid (Debian unstable) - For latest packages

### Modified Command Format {#modified-command-format}

Add `distro` and `codename` parameters before bash:

```bash
curl -1sLf \
'https://dl.cloudsmith.io/public/coolercontrol/coolercontrol/setup.deb.sh' \
| sudo -E distro=debian codename=trixie bash
```

> 💡 **Tip:** Always verify the script URL is from an official source before running it with elevated privileges.

---

### General Pattern for Other Repositories {#general-pattern-for-other-repositories}

For any 3rd-party Debian repository setup script:

1. **Download and inspect** the script first (optional but recommended)
2. **Add parameters:** `distro=debian codename=trixie`
3. **Pipe to bash with `sudo`:** `| sudo -E distro=debian codename=trixie bash`

---

## Important Considerations {#important-considerations}

### Security & Compatibility {#security--compatibility}

- **Verify repository sources** before adding them to your system
- **Test applications** after installation to ensure compatibility
- **Monitor for updates** from 3rd-party maintainers

### When NOT to Use This Method {#when-not-to-use-this-method}

- If the application provides a native PikaOS package (use that instead)
- If the repository already supports Debian testing/unstable directly
- For critical production systems where stability is paramount

---

## Related Guides {#related-guides}

* [**Documentation Guidelines**](/10-getting-involved/02-documentation-guidelines) — Markdown standards reference
