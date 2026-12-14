# NestDroid

NestDroid turns Android into a desktop. It adds a taskbar, windows, a Start menu and a set of built-in apps to the phone. It also gives you a private sandbox, an encrypted vault and an encrypted tunnel.

**Latest release: 1.14.2** — [Download the APK](https://github.com/Tripartitus/nestdroid-releases/releases/download/v1.14.2/nestdroid-1.14.2.apk) · [Release notes](https://github.com/Tripartitus/nestdroid-releases/releases/tag/v1.14.2) · 9,894,813 bytes · SHA-256 `53f038e3ee023546a77152c712e0f8821dd9e4ce4cd41bef07f5ca57b0f46bfe`

This repository holds app information, screenshots and signed APKs only. It has no source code.

## What it does

- **Desktop.** A taskbar on the right and app icons on the left. This horizontal layout is the default.
- **Vertical mode.** Use the phone layout with the taskbar at the bottom. Change it in Settings › Screen.
- **Windows.** Open more than one app at a time. Move, minimize, maximize and close each window.
- **Wide layouts.** Notes shows folders and the editor side by side. Calculator shows its history next to the keypad. Clock shows a tab rail.
- **Built-in apps.** Files, Notes, Calculator, Clock, Media, Browser, Music, Terminal and Minesweeper.
- **Privacy.** Encrypted vault, firewall, traffic monitor and TLS guard. NestDroid keeps no logs.
- **Sandbox and container.** Run apps and files in an isolated guest.
- **Wine and handheld.** Run Windows programs. Play Game Boy and DS games.
- **Tunnel.** WireGuard and WARP, with host-mediated egress.
- **Updates.** The in-app updater reads [Tripartitus/nestdroid-updates](https://github.com/Tripartitus/nestdroid-updates).

## Screenshots

All screenshots are from the 1.14.1 build unless labelled after 1.14.2.

| | |
| --- | --- |
| ![Lock screen](docs/screenshots/01-lock-screen.png) | ![Desktop, horizontal, dark](docs/screenshots/02-desktop-horizontal-dark.png) |
| **Lock screen.** Local admin account and one-tap unlock. | **Desktop, horizontal, dark.** Taskbar on the right, icons on the left. |
| ![Desktop, horizontal, light](docs/screenshots/03-desktop-horizontal-light.png) | ![Desktop, vertical, dark](docs/screenshots/04-desktop-vertical-dark.png) |
| **Desktop, horizontal, light.** The same layout in the light theme. | **Desktop, vertical, dark.** Phone layout with the taskbar at the bottom. |
| ![Desktop, vertical, light](docs/screenshots/05-desktop-vertical-light.png) | ![Start menu](docs/screenshots/06-start-menu.png) |
| **Desktop, vertical, light.** The phone layout in the light theme. | **Start menu.** Pinned apps, recent apps and search. |
| ![Search](docs/screenshots/07-search.png) | ![Quick ring](docs/screenshots/08-quick-ring.png) |
| **Search.** Finds apps, settings and actions. | **Quick ring.** Long-press Start for quick actions. |
| ![Settings](docs/screenshots/09-settings.png) | ![Notes](docs/screenshots/10-notes.png) |
| **Settings.** Theme, wallpaper, desktop, taskbar and screen. | **Notes.** Folders and the editor side by side. |
| ![Calculator](docs/screenshots/11-calculator.png) | ![Clock](docs/screenshots/12-clock.png) |
| **Calculator.** History next to the keypad. | **Clock.** Clock, stopwatch and timer on a left tab rail. |
| ![Files](docs/screenshots/13-files.png) | ![Security](docs/screenshots/14-security.png) |
| **Files.** Downloads, files, media and the sandbox in one browser. | **Security.** Firewall, traffic monitor and TLS guard. |
| ![Vault](docs/screenshots/15-vault.png) | ![Sandbox](docs/screenshots/16-sandbox.png) |
| **Vault.** Files sealed with the device keystore. | **Sandbox.** Guest status, virtual device and reset controls. |

![Tunnel](docs/screenshots/17-tunnel.png)

**Tunnel.** WireGuard and WARP status, with a custom gateway.

## Window resize

A page lays itself out for the window width it has, and it re-lays out while the
resize handle moves. See [the resize proof](docs/screenshots/resize/README.md)
for the same six windows at narrow, half and full width.

| | | |
| --- | --- | --- |
| ![Notes, narrow](docs/screenshots/resize/notes-narrow.png) | ![Notes, half](docs/screenshots/resize/notes-half.png) | ![Notes, full](docs/screenshots/resize/notes-full.png) |
| **Notes, 174 dp.** List only. | **Notes, 298 dp.** List and editor. | **Notes, 544 dp.** Split. |
| ![Calculator, narrow](docs/screenshots/resize/calculator-narrow.png) | ![Calculator, half](docs/screenshots/resize/calculator-half.png) | ![Calculator, full](docs/screenshots/resize/calculator-full.png) |
| **Calculator, 198 dp.** One column. | **Calculator, 462 dp.** History and keypad. | **Calculator, 544 dp.** Split. |

## Install

1. Download `nestdroid-1.14.1.apk`.
2. Open the file. Allow installs from this source when Android asks.
3. Open NestDroid and create the local administrator account. The account stays on the device.

NestDroid runs on Android 8.0 and newer.

## Latest version

**NestDroid 1.14.1** (versionCode 11401)

- **APK:** [nestdroid-1.14.1.apk](https://github.com/Tripartitus/nestdroid-releases/releases/download/v1.14.1/nestdroid-1.14.1.apk)
- **Size:** 9,893,301 bytes
- **SHA-256:** `06147d61f7403e14b70fcf76fc0b4df1c03435cc0b077130efc5357482baff44`
- **Release page:** [NestDroid 1.14.1](https://github.com/Tripartitus/nestdroid-releases/releases/tag/v1.14.1)

## Signing

Every APK from 1.13.7 on uses the same fixed release key. A new version installs over an older version and keeps your data.

Check the SHA-256 before you install.

## Support

If you like NestDroid, you can [buy me a coffee](https://buymeacoffee.com/cabelotus).

---

NestDroid is made by **Cabelotus**.
