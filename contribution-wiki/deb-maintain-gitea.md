---
title: "Maintaining DEB Packages on Gitea"
description: "## Getting the build template"
published: true
date: 2026-12-29T05:00:00.000Z
tags:
editor: markdown
dateCreated: 2026-12-29T05:00:00.000Z
---

# PikaOS build template

## Getting the build template

git clone https://git.pika-os.com/general-packages/pika-pkg-template foo

cd foo

## What's inside?

- main.sh: Generates deb files for standard debian packaging struture via dpkg-buildpackage.

- gitea workflows.

- debian dir: containing a very simple template of standard debian packaging structure.

## What does the pika build workflow want?

All of what the PikaOS package build workflow wants, is finding .deb files inside ./output after executing ./main.sh

# Creating DEB Files

## Using the standard debian struture (Optimal)

This is the official by the book method, that generates build files that would be accepted not only by PikaOS gitea workflow, but also any other standard debian builder (such as buildd, or launchpad)

This Also offers other banefits such as:

- shlibs integration and automatic runtime dependecy detection.

- automatic permission fixes.

- Easier multilib.

- Allows for much simplier and less detailed file placement (for example just put /usr/lib/include in the -dev.install and just usr in the normal .install, and it will sort it out automatically and won't cause file conflicts)

### debian/control — The Metadata

This file tells APT and dpkg what your package is, what it needs, and how it relates to other packages.

A typical control file has two sections:

1.	Source stanza

2.	Binary package stanza(s)

#### Source Section

```
Source: foo
Section: utils
Priority: optional
Maintainer: Your Name
Build-Depends:
    debhelper-compat (= 13),
  cmake,
  libfoo-dev
Standards-Version: 4.6.2
Rules-Requires-Root: no
```

Field-by-field

Source

- Name of the source package

- Usually matches the main binary package

- Used by build systems and source repos

Section

- Category shown in package managers

- Common ones: utils, libs, devel, graphics, x11, admin

Priority

- Importance level

- Almost always optional unless core system stuff

Maintainer

- Who is responsible for the package

- Must be a real contact

Build-Depends

- Packages required to build this package

- These are installed in the build environment only

- -dev libraries usually go here

Example:

Build-Depends: cmake, pkg-config, libgtk-3-dev

Standards-Version

- Debian policy version

- Mostly informational, but lint tools care

Rules-Requires-Root

- no means the build does not require root

- This is the modern, preferred value

#### Binary Package Section

Each binary package gets its own stanza.

```
Package: foobar
Architecture: amd64
Depends: ${shlibs:Depends}, ${misc:Depends}
Description: My cool app
 A longer description that can span
 multiple lines and explains what
 the package actually does.
```

Package

- Binary package name

- This is what users install

Architecture

- amd64, i386, linux-any, all

- Use linux-any unless the package will only work on amd64 and not i386 or vice versa.

- Use all for scripts or data-only packages

Depends

- Runtime dependencies

- Usually includes:

```
Depends:
    ${shlibs:Depends},
  ${misc:Depends}
```

- These placeholders are auto-filled by debhelper

- misc is standard package depends

- Shlibs is runtime dependencies automatically detected.

You can add manual deps:

```
Depends:
    ${shlibs:Depends},
  random-package,
  libfoobar (= ${binary:Version})
```

Description

- First line: short summary

- Following lines: long description

- Indented by one space (important!)

⸻

### debian/changelog — Versioning + Build Trigger

This file does three critical things:

1.	Defines the package version

2.	Controls rebuilds (Not in the PikaOS workflow though)

3.	Records history

Example:

```
foo (1.2.0-101pika1) pika; urgency=medium

  * Initial release
  * Added cool feature

 -- Your Name   Sat, 03 Feb 2026 12:00:00 +0000
```

#### Key parts

##### Name Format

Put the upstream/source name here

##### Version format

format: upstream-version-pikaos-revision

Example:

- 1.2.0-101pika1

- 2.0~100pika8

##### Urgency Format

- Rarely matters in practice

- medium is fine

### debian/rules — The Build Script

This is literally a Makefile.

Modern minimal rules file:

```
#!/usr/bin/make -f

%:
    dh $@
```

This will make debhelper automatically attempt to configure, build, and install to the package virtual root, but many packages require customization.

That single line expands into dozens of steps:

- configure

- build

- install

- strip

- compress

- dependency scanning

- packaging

#### What Is the “Package Virtual Root”?

During the build, nothing installs to /usr directly.

Instead, each package gets a fake root directory:

debian/<package-name>/

Example:

```
debian/foobar/usr/bin/my-app
debian/foobar/usr/share/my-package/data.json
```

This directory represents:

/

inside the final .deb

When the package installs:

debian/foobar/usr/bin/my-app → /usr/bin/my-app

This is why it’s called the package virtual root.

#### Overrides in debian/rules

An override replaces or extends a debhelper step.

General form:

```
override_dh_:
    commands here
```

Debhelper will:

- skip the default

- run your override instead

##### override_dh_autoconfigure

Default behavior:

dh_autoconfigure

Usually runs:

- ./configure

- or cmake

- or meson

Override example:

```
override_dh_autoconfigure:
    dh_autoconfigure -- \
        -DCMAKE_BUILD_TYPE=Release \
        -DENABLE_WAYLAND=ON
```

Why override it?

- Pass custom flags

- Disable features

- Point to custom paths

You’re still using dh_autoconfigure, just controlling it.

##### override_dh_install (IMPORTANT)

This is one of the most powerful overrides.

Default behavior

```
dh_install
```

It:

- Reads .install files

- Copies files into debian/<package>/

#### Using dh_install plus extra logic

```
override_dh_install:
    dh_install
    mkdir -p debian/my-package/etc/my-package
    cp extra.conf debian/my-package/etc/my-package/
```

This is completely valid and very common.

You’re:

1.	Letting debhelper do the normal install

2.	Then manually adjusting the package root

Everything you touch must go under:

debian/<package-name>/

### .install Files — Splitting Packages Properly

These files tell dh_install what goes where.

#### Single package

debian/my-package.install

usr

#### Runtime + -dev split

Runtime package

debian/libfoo1.install

usr

Development package

debian/libfoo-dev.install

```
usr/include/foo/*.h
usr/lib/$(DEB_HOST_MULTIARCH)/libfoo.so
usr/lib/$(DEB_HOST_MULTIARCH)/pkgconfig/foo.pc
```

Note: $(DEB_HOST_MULTIARCH) in rules and install files will be replaced by debhelper with the target arch (x86_64-linux-gnu)

Why split?

- Users don’t need headers

- Saves disk space

- Debian policy expects this

Control file must match

```
Package: libfoo1
Description: Foo runtime library

Package: libfoo-dev
Depends: libfoo1 (= ${binary:Version})
Description: Foo development files
```

### Maintainer Scripts (Lifecycle Hooks)

These are shell scripts placed in debian/.

They run on the user’s system, not during build.

#### postinst

Runs after install or upgrade

Common uses:

- Update caches

- Create users

- Enable systemd services

Example:

```
#!/bin/sh
set -e

systemctl daemon-reload || true
systemctl enable my-service || true
```

#### prerm

Runs before removal or upgrade

Used for:

- Stopping services

- Graceful shutdown

```
#!/bin/sh
set -e

systemctl stop my-service || true
```

#### postrm

Runs after removal

Used for:

- Cleanup

- Purging config (on purge)

```
#!/bin/sh
set -e

if [ "$1" = "purge" ]; then
    rm -rf /etc/my-package
fi
```

#### preinst (rare)

Runs before install or upgrade

## Using other methods to generate debs such as cpack

This will only be accepted if absolutely necessary, and the debs must have proper versioning meta data, and proper filenames when moved to ./output
<!-- wiki-sync -->
