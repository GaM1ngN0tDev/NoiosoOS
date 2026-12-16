# NoiosoOS

<p align="center">
  <img src="assets/banner.svg" alt="NoiosoOS" width="100%">
</p>

<p align="center">
  <a href="https://gam1ngn0tdev.github.io/NoiosoOS/">Website</a> ·
  <a href="https://github.com/GaM1ngN0tDev/NoiosoOS/blob/main/LICENSE">License</a> ·
  <a href="#how-to-contribute--support">Contribute</a>
</p>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-work%20in%20progress-6e6e6e">
  <img alt="license" src="https://img.shields.io/badge/license-Apache%202.0-6e6e6e">
</p>

> A minimalist, privacy-first Android operating system built to protect your data and save you from screen addiction

Modern smartphones are engineered to hijack your attention. **NoiosoOS** (Italian for *"BoringOS"*) is designed to do the exact opposite. It gives you your time back through aggressive, hard-coded social media limits and a clean, distraction free interface.

🚧 **Project status:** work in progress. Due to current hardware limitations, full OS compilation is on pause, development is currently focused on the custom, preinstalled application suite.

---

## Why NoiosoOS?

The concept started with a simple rule to fight mindless scrolling: **the 10+5 rule.**

By default, NoiosoOS strictly limits your daily social media usage to **10 minutes**. If you absolutely need more, you can request a final **5-minute extension**. Once those 15 total minutes are up, NoiosoOS locks you out of social apps for the rest of the day: no overrides, no loops. You wait until tomorrow.

Combined with an integrated minimalist launcher, NoiosoOS turns your phone back into a utility tool, not an attention trap.

You can actually get your privacy back by controlling the Settings → Privacy. There are a lot of permissions (sensors, Wi-Fi scanning, beacons, everything) that you can control. You can have a toggle in Quick Settings that kills your mic and camera (temporarily; when you toggle it off, it starts working again it won't auto destroy!) Or better, a toggle that kills WiFi, Bluetooth, and SIM (for better security, if you want)

## Disclaimer
NoiosoOS is an independent, community-driven project based on the LineageOS source code. It is not affiliated with, endorsed by, or sponsored by LineageOS, LLC, Google LLC, or any device manufacturer.

---

## The preinstalled app suite

To keep a cohesive, distraction-free aesthetic, NoiosoOS replaces standard bloated apps with heavily optimized, Material 3 AOSP variants and custom utilities.

### Core utilities
* **NoiosoTime** *(work in progress)*  the core system engine. Acts as a digital "ticking time bomb" for social apps, enforcing the 10+5 minute daily lockout rule.
* **NoiosoHome** *(beta, ready to try)*  the default minimalist launcher. Black background, white text, core apps front and center, everything else sorted by usefulness instead of the alphabet.
* **NoiosoPhone** *(work in progress, ready to try)*  dial pad, contacts, call log, and a full in-call screen, built so it can be set as your default phone app.
* **NoiosoStore** *(work in progress)* a privacy-respecting app repository. Designed similarly to Aurora Store: fetch open-source apps and your essential Google Play apps without the tracking, while encouraging mindful downloading.

### Everyday tools
* **Browser** a lightweight, Chromium-based browser stripped down to a minimal, distraction-free layout.
* **Messages** built on AOSP foundations, refreshed with Material 3 design.
* **Settings** a streamlined version of the Android settings app, tucked away so you spend less time tweaking options.
* **Camera & Gallery** clean, tracker free AOSP multimedia tools that focus purely on capturing and viewing your memories, no cloud bloat.
* **Timer & Podcast** simplified utilities for your daily routine, with no algorithmic recommendations pushed at you.

Every app you see here is open source, in this repo. You're welcome to use it just check the [Apache License 2.0](https://github.com/GaM1ngN0tDev/NoiosoOS/blob/main/LICENSE) first.

---

## How to contribute & support

I currently **lack the high-powered machine and disk space needed to compile full Android ROM builds**, so help from the open-source community is very welcome.

If you're an Android developer, ROM maintainer, or designer, you can help by:
1. Contributing to the standalone app repositories (like `NoiosoHome` and `NoiosoPhone`).
2. Helping set up automated GitHub Actions/CI pipelines to build the system images remotely.
3. Translating the launcher and app UI strings into other languages.

I'm still figuring out the visual language for the rest of the system, ideas and design feedback welcome too.

Right now I'm finding a way to make an easy way to build NoiosoOS without any knowledge, just a terminal CLI, NoiosoOS-Builder CLI as I call it, BYONO (Build Your Own NoiosoOS Unofficial or Official Build). Official builds must follow the rules: if you dare place something like malware, you will be banned from the community. (NoiosoOS-Builder CLI is under construction.)

---

## License

This project is open source, distributed under the [Apache License 2.0](https://github.com/GaM1ngN0tDev/NoiosoOS/blob/main/LICENSE).
