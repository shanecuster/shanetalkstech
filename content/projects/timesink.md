---
title: "timesink"
description: "screen-time monitor for Hyprland and Android, synced through your own server"
weight: 3
---

A screen-time monitor that shows where your time goes, in your terminal and on your Android phone. Sync your devices through your own server instead of handing your habits to a cloud service.

No accounts, no ads. Your data stays yours. Free software under the MIT licence.

**Status:** work in progress. Desktop tracking currently needs Hyprland.

[Install](#install) · Google Play (coming soon) · [Source on GitHub](https://github.com/shanecuster/timesink)

## What it does

- **Counts what you're using.** Only the focused window, and not while you're idle.
- **Many views.** Today, 7 and 30 days, year, all time, week, quarter or custom dates.
- **Trends.** Compare with the period before, and see records and daily bars split by category.
- **Categories.** Group apps and websites however you like.
- **Listening time.** Tracked separately from focus time.
- **Website time.** Optional Zen and Firefox extension, main domain only.
- **Exports.** CSV, JSON, Markdown or HTML.
- **Optional sync.** To a CouchDB server you run yourself.
- **Device control.** Show or hide devices, flag test ones, or remove old ones.

## On the desktop

A small background service records, and the terminal interface shows it. Eight themes match tuxwire and zerohour.

By default it stores the app name, not window or page titles. In terminals it stores the program running, not the command line.

## On your phone

An Android app with the same terminal look. It can record the phone's own app use (off until you allow it) and pauses when the battery is low.

{{< phones >}}
{{< phone src="timesink-android-today.png" alt="the Today view with category, application and site bars" caption="today (demo data)" >}}
{{< phone src="timesink-android-week.png" alt="the 7 days view with an hour-by-day heatmap" caption="a week by day and hour" >}}
{{< phone src="timesink-android-alltime.png" alt="the All time view with totals by month" caption="months of history" >}}
{{< /phones >}}

Rename apps and websites and sort them into your own categories, right on the phone.

{{< phones >}}
{{< phone src="timesink-android-app-edit.png" alt="editing an application's name and category" caption="apps" >}}
{{< phone src="timesink-android-site-edit.png" alt="editing a website's name and category" caption="websites" >}}
{{< /phones >}}

On a foldable it uses the whole screen.

{{< shot src="timesink-android-unfolded-today.png" alt="timesink unfolded: categories, applications and sites on the left, timeline and listening on the right" caption="today, unfolded" >}}

{{< shot src="timesink-android-unfolded-custom.png" alt="timesink unfolded showing a custom date range" caption="any date range, unfolded" >}}

## How they connect

Syncing without a cloud service is a big reason I built it. Each device uploads its own data and downloads the others'.

```text
  timesink (desktop) <───>  your CouchDB  <───> timesink (android)
                           (optional, your server)

  both built on timesink-core, one engine written in Rust
```

- **What travels:** app, listening and website time, plus your names and categories. Never window titles.
- **When:** when you ask. The phone also syncs when the app opens (you can switch that off) and when you pull down. Background updates are opt-in.
- **Who sees it:** you, and anyone who administers your server. Nothing is sent to me.

## Install

### Android

Coming soon to Google Play.

### Desktop (Hyprland)

Build it from source. The service file uses systemd.

1. Install Rust, then a C toolchain:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# C toolchain, pick your distro
sudo apt install build-essential pkg-config     # Debian, Ubuntu
sudo pacman -S base-devel pkg-config            # Arch, CachyOS
sudo dnf groupinstall "Development Tools"       # Fedora
```

2. Build and install it:

```bash
git clone https://github.com/shanecuster/timesink.git
cd timesink
cargo install --path crates/timesink-daemon
cargo install --path crates/timesink-tui
```

3. Start recording, then open it:

```bash
mkdir -p ~/.config/systemd/user
cp contrib/timesink-daemon.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now timesink-daemon
timesink
```

Sync and the browser extension are set up separately; see the [README](https://github.com/shanecuster/timesink#readme).

## Links

[Privacy policy](https://github.com/shanecuster/timesink-android/blob/master/PRIVACY.md) · [Report an issue](https://github.com/shanecuster/timesink/issues) · [Terminal source](https://github.com/shanecuster/timesink) · [Android source](https://github.com/shanecuster/timesink-android)
