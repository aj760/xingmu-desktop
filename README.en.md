<div align="center">

<img src="docs/brand/icon.svg" width="96" alt="XingMu Desktop icon">

# XingMu Desktop

**A clean home screen for China-market TVs.**

An Android TV launcher designed after Apple TV: no ads, no recommendation feed — just your apps, wallpapers and aerial screensaver. Built for Xiaomi, TCL, Skyworth, Sony and other TVs, as well as boxes and projectors. Starts automatically on boot and stays alive in standby.

[中文](README.md) · **English**

<img alt="Android TV 5.0+" src="https://img.shields.io/badge/Android%20TV-5.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white">
<img alt="Version" src="https://img.shields.io/badge/version-1.15-2997ff?style=flat-square">
<img alt="License" src="https://img.shields.io/badge/license-MIT-555555?style=flat-square">

![XingMu Desktop home](site/img/home.jpg)

> **Note**: This repository publishes build artifacts and documentation only. Source code is not included.

</div>

## Features

<p align="center">
  <img src="site/img/focus.jpg" width="49%" alt="Glass plate with the first app row">
  <img src="site/img/grid.jpg" width="49%" alt="App grid after scrolling">
</p>

- **Home**: a row of favorite apps on a glass plate, with the full app grid below — including hidden system apps like Xiaomi's App Store and Mi Home.
- **Organize**: long-press OK (or Menu) to move, group into folders, hide, uninstall, or set an app to open on boot. HDMI inputs can be mapped to Apple TV, PlayStation, Switch, Xbox, PC icons.
- **Organize from your phone**: scan the QR code on the TV to get the same icon grid on your phone — drag to reorder, rename, change icons, group or hide.
- **Icon library**: ready-made 16:9 tiles for popular apps, several per app, each with its source credited.
- **Control Center**: press Up from the first row to open — inputs, network, settings, volume, brightness and personalization.
- **Full-screen settings**: left menu + right list covering network, general settings, APK transfer, cinema mode and about. Translucent black panel shows the wallpaper through it.
- **Network settings**: view connection status, scan nearby Wi-Fi and join with a password right on the TV, no system settings needed.
- **APK transfer**: scan the QR code to open a phone page that accepts and installs APKs only — no IP address shown on screen.
- **Cinema mode**: a single switch for a distraction-free viewing state.
- **Screensaver**: 114 Apple TV aerial clips, 4K or 4K Dolby Vision when supported, plus photos, clock or local videos added from your phone.
- **Wallpapers**: Bing daily image, 14 built-in wallpapers, photos/videos sent from your phone, or aerials that play behind the tiles after 10 seconds idle.
- **Personalization**: 4/5/6 apps per row, single or double row, clock size and position, app names, focus style and key sounds.

<p align="center">
  <img src="site/img/folder.jpg" width="49%" alt="Open folder">
  <img src="site/img/control-center.jpg" width="49%" alt="Control Center">
</p>

<p align="center">
  <img src="site/img/screensaver-aerial.jpg" width="49%" alt="Aerial screensaver">
  <img src="site/img/screensaver-clock.jpg" width="49%" alt="Clock screensaver">
</p>

## Download

| Package | Use for |
|---|---|
| [`XingMuDesktop-1.15-standard.apk`](downloads/v1.15/XingMuDesktop-1.15-standard.apk) | Android 5.0 and above — install this first |
| [`XingMuDesktop-1.15-guard.apk`](downloads/v1.15/XingMuDesktop-1.15-guard.apk) | When standard fails to install or the TV blocks launcher-type apps |

Update site and past releases: <https://xingmu-launcher-update.pages.dev>; full changelog in [`notes.json`](notes.json).

## Installation

No root, no changes to system apps, fully reversible. Keep your computer and TV on the same network.

### 1. Enable ADB debugging on the TV

| TV | How |
|---|---|
| **Xiaomi / Redmi** | Settings → About → tap "Product Model" repeatedly to enable developer mode, then Settings → Account & Security, turn on "ADB debugging" and "Install unknown apps" |
| **TCL / Thunderbird** | Settings → About → Device info, quickly press directional keys, open ADB under "More" at the bottom |
| **Hisense / Vidda** | Settings → Sound, turn off Dolby Atmos; in Pro Audio Settings → Sound Balance quickly alternate OK / Menu until "M" appears, then enter factory menu, change To Fac from U to M and reboot. Only change this once — wrong settings can break USB |
| **OPPO (incl. S1)** | Settings → System → About → Device model, press Up-Up-Right-Right then OK; then Settings → System → Developer options, enable "USB debugging" |
| **Other Android TV** | Settings → Device Preferences → About → tap "Build number" 7 times, then enable "USB debugging" in developer options |

The TV's IP is under Settings → Network → Connected network. On first connection, choose "Always allow" when asked for debugging access.

**For Android 11+ TVs with wireless debugging only, pair first** (e.g. Sony BRAVIA Android 14). On the TV open Settings → System → Developer options → **Wireless debugging** → **Pair device with pairing code**:

```bash
adb pair 192.168.1.20:37115   # IP:port on the pairing screen (example)
# Enter the 6-digit pairing code when prompted
adb connect 192.168.1.20:39201   # IP:port on the wireless debugging main screen (example)
```

### 2. Install

**Use an Agent (recommended)**: send the text below to an Agent that can run commands on your computer (WorkBuddy, Doubao Desktop, Trae, Claude Code, Codex, etc.):

```text
Please install the TV launcher "XingMu Desktop" on my TV and set it as the default home screen.
TV IP: <TV IP>

Read the install guide at https://xingmu-launcher-update.pages.dev/agent.md fully before acting,
then run the commands yourself on my computer — don't just list the steps. Tell me when you need me to operate the TV.
Finally, paste the raw output of these commands:
- adb shell "cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME"
- adb shell settings get secure enabled_accessibility_services
- after pressing Home: adb shell "dumpsys window | grep mCurrentFocus"
```

Once the Agent says it's done, check that `com.xingmu.launcher` appears in the `mCurrentFocus` output.

**Manual (ADB already on)**: download a package above, then:

```bash
adb connect 192.168.1.20:5555
adb install -r XingMuDesktop-1.15-standard.apk
adb shell pm grant com.xingmu.launcher android.permission.WRITE_SECURE_SETTINGS
adb shell cmd notification allow_listener com.xingmu.launcher/com.xingmu.launcher.guard.RevivalListener
adb shell appops set com.xingmu.launcher SYSTEM_ALERT_WINDOW allow
adb shell am start -n com.xingmu.launcher/.MainActivity
adb shell cmd package compile -m speed -f com.xingmu.launcher
```

The last command makes the launcher smoother: wait until the desktop appears, then run it after 5 seconds; it takes tens of seconds.

**USB drive (no computer)**: copy the APK to a USB drive and open it with the TV's file manager.

After installing, press Home: when asked "which app", choose XingMu Desktop and then "Always". Most China-market TVs go straight back to the stock launcher instead — in that case open XingMu Desktop from your app list and follow the "Set as home" prompt to enable the accessibility service and notification access in TV settings.

### Restore

Settings → Apps → XingMu Desktop → Clear defaults, then press Home and choose your original launcher; or uninstall directly:

```bash
adb uninstall com.xingmu.launcher
```

## Supported devices

Xiaomi / Redmi, TCL / Thunderbird, Hisense / Vidda, Skyworth, Sony, Haier, OPPO and other China-market TVs and boxes, plus stock Android TV. See the table above for how to enable ADB on each brand.

<p align="center">
  <img src="site/img/menu.jpg" width="49%" alt="Long-press menu: move, hide, open on boot">
  <img src="site/img/folder.jpg" width="49%" alt="App folder">
</p>

## License

MIT License, see [LICENSE](LICENSE). Bundled fonts follow the [SIL Open Font License](FONT-LICENSE-OFL.txt).
