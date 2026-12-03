# Changelog

All notable changes to MK System Monitor are recorded here.
Version numbers follow the app's `versionName`.

## v1.1.3 — honest battery readings

On phones whose system power profile carries a placeholder capacity the app showed a
wrong 1000 mAh and blank charge fields. Placeholder values are now rejected in favour
of a measured estimate or "Unavailable", the energy counter is used when the charge
counter is missing, and the discharging state shows an estimated time left.

**Artifact:** `Mk_System_Monitor.apk` · 371 KB · `versionCode 5` · minSdk 29 (Android 10) · targetSdk 36 (Android 16)

## v1.1.2 — transparent app icon

The launcher icon carried black corners, so the logo inside the app showed a dark
square on the light theme. The corners are now cut out to transparency and every
density is regenerated from the clean master.

**Artifact:** `Mk_System_Monitor.apk` · 371 KB · `versionCode 4` · minSdk 29 (Android 10) · targetSdk 36 (Android 16)

## v1.1.1 — light theme by default

A fresh install kept opening in dark mode. The default palette is now light, so the
app matches the screenshots and the site on first launch; Settings → Appearance still
offers Light, Dark and System.

**Artifact:** `Mk_System_Monitor.apk` · 359 KB · `versionCode 3` · minSdk 29 (Android 10) · targetSdk 36 (Android 16)

## v1.1.0 — first public release

**Artifact:** `Mk_System_Monitor.apk` · 356 KB · `versionCode 2` · minSdk 29 (Android 10) · targetSdk 36 (Android 16)

### Monitoring
- Home dashboard summarises CPU, RAM, battery and temperature with live updates.
- CPU: total load, per-core load, clock speed, core count and architecture.
- GPU: renderer and load, refresh-rate-accurate FPS, GPU temperature; several sources including Adreno sysfs.
- RAM: used / free / cached / total, memory type, history graph.
- Battery: correct Charging / Discharging / Full / Not Charging detection, charging speed (W),
  current with the right unit and sign, voltage, temperature, health, design / full charge / remaining capacity.
- Thermal: CPU/GPU/battery/charger/skin temperatures from thermal zones, plus maximum temperature.
- Storage: exact `long` byte counts for internal and removable SD storage, shown as rings.
- Network: live download/upload, ping, top sites, Wi-Fi link speed, connection type.

### App management
- Apps tab with All / User / System / Running filters, search by name or package, and sorting.
- App details screen, Clear Data, Force Stop and an uninstall confirmation.
- **Uninstall via ADB (No Root)** dialog for protected system packages, with copyable
  `adb shell pm uninstall -k --user 0 <pkg>` and `adb shell cmd package install-existing <pkg>` commands.
- APK and app sizes (including split APKs).

### New features
- **Per-app internet blocker (no root):** a local `VpnService` firewall; only blocked apps lose traffic,
  everything else keeps normal speed outside the VPN. The list and its status persist and are restored after boot.
- **Per-app RAM:** PSS (MB) of running apps, optional root scan when `su` exists, and an
  "OS Restricted" label for apps Android will not report — no estimated numbers.
- **Today's app data usage:** per-app download/upload since local midnight through `NetworkStatsManager`, expandable.
- **First-launch permission onboarding:** Usage Access, Notifications and VPN requested step by step with status badges.
- **About & Privacy** page (bottom of Quick Access) with developer, contact and privacy information.

### Chipset detection
- New `ChipsetDatabase` with correct commercial names for Snapdragon, MediaTek Dimensity/Helio,
  Samsung Exynos, Google Tensor, Unisoc, HiSilicon Kirin, Rockchip and x86 platforms.
- Several signals combined: `Build.SOC_*` (API 31+), system properties, `/sys/devices/soc0/*`,
  `/proc/cpuinfo` (implementer/part), device-tree `compatible`, GPU renderer and clock bins.
- Device model is never hard-coded; when uncertain the app honestly reports `Unknown Chipset`.

### Performance and stability
- Telemetry polling runs off the UI thread; polling follows the active tab, and `Choreographer` FPS bits run only on tabs that need them.
- In-memory `SharedPreferences` cache (O(1) block checks), thermal-zone and CPU-frequency caches,
  a regex-free `meminfo` parser, and app-icon cache eviction.
- Live graph history survives theme and language changes.
- Fixed a startup crash caused by not terminating `EGL_DEFAULT_DISPLAY`; added a crash fallback screen.
