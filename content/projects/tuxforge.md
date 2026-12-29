---
title: "tuxforge"
description: "terminal dashboard that shows everything about your Linux PC"
weight: 4
---

A terminal dashboard that shows everything about a Linux PC. Think fastfetch, with much more depth: hardware, packages, pending updates, backups and your shell habits, all in one place.

It only reports. It never installs, updates or changes anything, and never runs `sudo`. Free software under the MIT licence.

[Install](#install) · [Source on GitHub](https://github.com/shanecuster/tuxforge)

{{< shot src="tuxforge-overview.png" alt="the tuxforge Overview: distro logo, system details, usage gauges and history graphs" caption="overview" >}}

## What it does

- **Overview.** Distro logo, kernel, desktop, uptime, OS age and usage gauges.
- **Hardware.** CPU per thread, GPUs, RAM, drive health, network and temperatures.
- **Software.** Kernel, plus repo, AUR or foreign, Flatpak and AppImage lists.
- **Updates.** Pending package and firmware updates, and upgrade history.
- **Insights.** Restic backups, failed services, orphans, snapshots and boot time.
- **Commands.** Top commands, alias suggestions and shell activity.
- **Themes.** Pick one with `t` and preview it live.

## A closer look

{{< shot src="tuxforge-hardware.png" alt="the Hardware view with CPU, GPUs, memory, drives, network and temperatures" caption="hardware" >}}

{{< shot src="tuxforge-software.png" alt="the Software view with kernel details, package lists and install history" caption="software" >}}

{{< shot src="tuxforge-updates.png" alt="the Updates view with pending updates and a 26 week upgrade chart" caption="updates, report only" >}}

{{< shot src="tuxforge-insights.png" alt="the Insights view with backups, snapshots, boot time and leftover config files" caption="insights" >}}

{{< shot src="tuxforge-commands.png" alt="the Commands view with top commands, alias suggestions and shell activity" caption="commands" >}}

## Privacy

- Press `x` before a screenshot to hide the hostname, IP and MAC addresses, serial numbers and disk IDs.
- Shell history is reduced to command names. Full lines are read only if you press `f`.
- The network is used only to check for updates, and for your public IP if you turn that on.

## Supported distros

Package lists, updates and history work with pacman, apt, dnf and zypper, so Arch, CachyOS, Debian, Ubuntu, Fedora and openSUSE. The other views work on any distro. On openSUSE there is no upgrade history.

## Install

You need Rust 1.88 or newer, and a terminal with 24-bit colour and a font with braille characters.

1. Install git, Rust and a C compiler:

```bash
sudo pacman -S --needed git rust                # Arch, CachyOS
sudo apt install git build-essential            # Debian, Ubuntu (Rust from rustup.rs)
sudo dnf install git gcc cargo                  # Fedora
sudo zypper install git gcc cargo               # openSUSE
```

If your distro's Rust is older than 1.88, use [rustup.rs](https://rustup.rs) instead.

2. Build and install it:

```bash
git clone https://github.com/shanecuster/tuxforge.git
cd tuxforge
cargo install --path . --locked
tuxforge
```

Some extras, like drive health and RAM speed, need optional packages or a one-time command. The [README](https://github.com/shanecuster/tuxforge#readme) lists them.

## Links

[Report an issue](https://github.com/shanecuster/tuxforge/issues) · [Source](https://github.com/shanecuster/tuxforge) · [Credits](https://github.com/shanecuster/tuxforge/blob/master/CREDITS.md)
