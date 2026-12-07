<div align="center">

<img src="docs/app-icon.png?v=3" width="96" alt="MK System Monitor">

# MK System Monitor

**Every beat of your phone, on one screen.**
CPU · GPU · RAM · battery · temperature · storage · network — plus an app manager and a no-root per-app internet blocker.

[![Download APK](https://img.shields.io/badge/⬇️_APK_Download-v1.1.3-f97316?style=for-the-badge)](https://github.com/Mk4u-Me/mk-system-monitor/releases/latest/download/Mk_System_Monitor.apk)
[![Website](https://img.shields.io/badge/🌐_Website-mk4u--me.github.io-a855f7?style=for-the-badge)](https://mk4u-me.github.io/mk-system-monitor/)
[![Android](https://img.shields.io/badge/Android-10_–_16-4ade80?style=for-the-badge)](#-requirements)

**Version 1.1.3** · 371 KB · no root · no ads · no internet permission

</div>

---

## 📸 Screenshots

<div align="center">

| Home dashboard | CPU monitor | RAM monitor |
|:--:|:--:|:--:|
| <img src="docs/screenshots/01-home-dashboard.png?v=2" width="240"> | <img src="docs/screenshots/02-monitor-cpu.png?v=2" width="240"> | <img src="docs/screenshots/03-monitor-ram.png?v=2" width="240"> |

| Battery monitor | Apps manager | Storage manager |
|:--:|:--:|:--:|
| <img src="docs/screenshots/04-monitor-battery.png?v=2" width="240"> | <img src="docs/screenshots/05-apps-manager.png?v=2" width="240"> | <img src="docs/screenshots/06-tools-storage.png?v=2" width="240"> |

| Network & data usage | | |
|:--:|:--:|:--:|
| <img src="docs/screenshots/07-tools-network.png?v=2" width="240"> | | |

</div>

---

## ⬇️ Download & install

The installable APK is a single file:

**➡️ [`Mk_System_Monitor.apk`](https://github.com/Mk4u-Me/mk-system-monitor/releases/latest/download/Mk_System_Monitor.apk)** — all releases are [here](https://github.com/Mk4u-Me/mk-system-monitor/releases).

1. Download the APK.
2. Open the file → **Settings → Allow from this source** (one time only).
3. Tap **Install**; if Play Protect warns, choose **More details → Install anyway**.
4. Open the app and use **Setup Permissions** to grant Usage Access, Notifications and VPN.

Step-by-step guide: **[install guide](https://mk4u-me.github.io/mk-system-monitor/download.html)** · plain text version: [`INSTALL.txt`](INSTALL.txt)

> ⚠️ The app is distributed outside the Play Store, so Android shows the standard "unknown app" warning — that is expected. Always download it from this repository's releases or the official website.

---

## ✨ Features

- **Live CPU** — total and per-core load, clock speed, core count, architecture, live all graphs.
- **GPU & FPS** — GPU renderer and load, refresh-rate-accurate FPS, GPU temperature.
- **RAM** — used / free / cached / total, memory type, history graph.
- **Battery** — charging state, charging speed (W), current, voltage, temperature, health, design and full-charge capacity.
- **Thermal** — CPU/GPU/battery/charger/skin temperatures from thermal zones.
- **Storage** — exact byte counts for internal and external (SD) storage.
- **Network** — live download/upload, signal, local IP, interface, today's per-app data usage.
- **Apps manager** — all/user/system/running filters, search, app info, clear data, force stop, uninstall; ADB command helper for system apps.
- **Internet blocker (no root)** — block any single app through a local VPN firewall; other apps keep full speed.
- **Per-app RAM** — how much memory each running app holds (optional root scan).
- **Chipset detection** — Snapdragon, Dimensity/Helio, Exynos, Tensor, Kirin, Unisoc and more, from several hardware signals.
- **English + বাংলা** interface, **light / dark / system** theme, custom refresh interval.

---

## 🖥️ Requirements

| Item | Requirement |
|---|---|
| Android | 10 (API 29) – 16 (API 36) |
| Architecture | arm64-v8a / armeabi-v7a |
| Root | not required |
| Size | APK 371 KB · about 2 MB installed |
| Internet | the app has **no** `INTERNET` permission |

### Permissions and why they exist

| Permission | Why it is needed |
|---|---|
| `PACKAGE_USAGE_STATS` (Usage Access) | per-app data usage and running apps |
| `QUERY_ALL_PACKAGES` | listing installed apps, their sizes and details |
| `KILL_BACKGROUND_PROCESSES` | stopping background apps |
| `REQUEST_DELETE_PACKAGES` | launching the uninstall dialog |
| `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` | network speed, Wi-Fi link speed |
| `FOREGROUND_SERVICE`, `POST_NOTIFICATIONS` | status notification while the blocker runs |
| `RECEIVE_BOOT_COMPLETED` | restoring blocker rules after a restart |
| `BIND_VPN_SERVICE` | local firewall only — nothing connects to a server |

---

## ❓ FAQ

**Install fails / "App not installed"?** An older build signed with a different key may still be installed — uninstall it first, then install this APK.

**Some apps show no RAM or data?** Android 10+ does not allow reading another app's memory without root. The app shows the OS limitation instead of guessing a number ("OS Restricted").

**The internet blocker will not start?** Android allows only one VPN at a time — turn off any other VPN app.

**How do I update?** Download the new APK and install it over the old one; settings and the block list are kept.

---

## 📘 Policy

- **Free and ad-free:** no paid tier, no serial key, no subscription, no ads or trackers.
- **Source code:** this repository contains only the **installable build, screenshots and documentation**. The application source is not public.
- **Your data:** with no `INTERNET` permission nothing can leave the device; settings and block lists stay on the phone.
- **Disclaimer:** the app is provided "as is", without warranty.

---

## 📧 Contact

- 🐙 GitHub: [github.com/Mk4u-Me](https://github.com/Mk4u-Me)
- ✈️ Telegram: [t.me/mk4u71](https://t.me/mk4u71)
- ✉️ Email: [mustakim4ume@gmail.com](mailto:mustakim4ume@gmail.com)
- 🌐 Website: [mk4u-me.github.io/mk-system-monitor](https://mk4u-me.github.io/mk-system-monitor/)

<div align="center">

🦺 **Developer:** K. Mustakim (Mk4u-Me) · © 2026 MK System Monitor

</div>
