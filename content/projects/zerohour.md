---
title: "zerohour"
description: "terminal and Android to-do list with countdowns, synced through your own server"
weight: 2
---

A to-do list with built-in countdowns that runs in your terminal and on your Android phone. Track things to do and dates to count down to, and sync them between devices through your own server instead of someone else's cloud.

No accounts, no ads, no tracking. Free software under the MIT licence.

[Install](#install) · Google Play (coming soon) · [Source on GitHub](https://github.com/shanecuster/zerohour)

{{< shot src="zerohour-tui-main.png" alt="zerohour in the terminal: title banner, a tasks list and an events list with countdowns" caption="the terminal version, with tasks on top and events below (demo data)" >}}

## What it does

- **Tasks and events in one view.** Priorities, due times, notes and an optional location.
- **Undo.** Take back a Done or a delete before it syncs.
- **Countdowns that repeat.** Add a birthday once and it rolls over every year.
- **Flexible repeats.** Chosen weekdays, every few weeks, or something like the 4th Thursday of November.
- **Multi-day events.** A daily reminder from the first day to the last.
- **Reminders.** Notifications on the desktop and on the phone, off until you switch them on.
- **Statistics.** Completions per week, streaks and on-time rate.
- **Optional sync.** Off by default, to a CouchDB server you run yourself.

## On the desktop

Keyboard driven. `a` adds, `Space` completes, `u` undoes, `?` shows every key. `N` cycles how notes appear: hidden, previewed in the list, or in a detail panel.

{{< shot src="zerohour-tui-stats.png" alt="the zerohour statistics screen with summary cards and a weekly bar chart" caption="statistics (demo data)" >}}

{{< shot src="zerohour-tui-themes.png" alt="the zerohour theme picker with color swatches" caption="themes preview live as you move through the list" >}}

## On your phone

A native Android app with the same terminal look and themes. Swipe right to finish a task, swipe left to delete it (it asks first), and pull down to sync. Locations and notes show under each title, and an error log under About stays on your phone until you choose to share it.

{{< phones >}}
{{< phone src="zerohour-android-tasks.png" alt="the Tasks tab with priorities, due times and repeat markers" caption="tasks (demo data)" >}}
{{< phone src="zerohour-android-events.png" alt="the Events tab with day countdowns" caption="events, counting down" >}}
{{< phone src="zerohour-android-stats.png" alt="the Stats tab with a weekly completions chart" caption="stats" >}}
{{< /phones >}}

Repeats and reminders can be as specific as you need.

{{< phones >}}
{{< phone src="zerohour-android-repeat.png" alt="editing an event that repeats on the 4th Thursday of November" caption="the 4th Thursday" >}}
{{< phone src="zerohour-android-weekday.png" alt="editing a task that repeats Monday to Thursday at 2 PM" caption="chosen weekdays" >}}
{{< phone src="zerohour-android-reminders.png" alt="the reminders settings with a lead time" caption="reminders" >}}
{{< /phones >}}

## How they connect

I built zerohour so my list could follow me between devices without a cloud service. Both apps share one Rust engine, and with sync on they meet at a CouchDB database on your own server.

```text
  zerohour (terminal) <───>  your CouchDB  <───> zerohour (android)
                           (optional, your server)

  both built on zerohour-core, one engine written in Rust
```

- **What travels:** tasks, events and completion history.
- **When:** in the terminal, at startup and when you press `r`, once sync is set up. On Android, when you ask, or at launch if you switch that on.
- **Who sees it:** you, and anyone who administers your server. Data is stored there unencrypted. Nothing is sent to me.

## Install

### Android

Coming soon to Google Play.

### Terminal

Build it from source.

1. Install Rust, then a C toolchain:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# C toolchain, pick your distro
sudo apt install build-essential pkg-config     # Debian, Ubuntu
sudo pacman -S base-devel pkg-config            # Arch, CachyOS
sudo dnf groupinstall "Development Tools"       # Fedora
```

2. Build and install it, with sync included:

```bash
git clone https://github.com/shanecuster/zerohour.git
cd zerohour
cargo install --path tui --features sync
zerohour
```

Leave off `--features sync` for a build with no network code. `zerohour --demo` opens it with sample data. A Nerd Font Mono terminal font looks best.

## Links

[Privacy policy](https://github.com/shanecuster/zerohour-android/blob/master/PRIVACY.md) · [Report an issue](https://github.com/shanecuster/zerohour/issues) · [Terminal source](https://github.com/shanecuster/zerohour) · [Android source](https://github.com/shanecuster/zerohour-android)
