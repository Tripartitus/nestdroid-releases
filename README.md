# NestDroid

NestDroid turns Android into a desktop you can carry. Apps open in movable
windows that you can drag, resize, minimize and maximize. The desktop has two
shapes: a horizontal desktop with the taskbar on the right, and a vertical phone
layout with the dock at the bottom.

It is also a container. Guest Android runs in a separate profile, Windows
programs run through Wine, and handheld games run in their own players. Your
vault, firewall, tunnel and traffic tools are built in, so the same device can
be a phone and a private workstation.

NestDroid is made by Cabelotus and is free to use.

## Features

- **Movable windows.** Drag a window, resize it from the edge, or maximize it. The content re-flows to the new width.
- **Horizontal and vertical.** Pick a side taskbar on a wide screen, or a bottom dock on a phone.
- **Guest Android.** Run apps in an isolated guest with its own storage.
- **Wine.** Run Windows programs on the phone.
- **Built-in apps.** Notes, Files, Calculator, Clock, Media, Browser, Music, Terminal, Minesweeper and more.
- **Private by default.** Encrypted vault, ordered firewall, guarded egress and a WireGuard tunnel.
- **Updates in the app.** Settings › Updates checks the signed release feed and installs the new build.

## Screenshots

### Horizontal desktop

![Horizontal desktop with the side taskbar](docs/screenshots/desktop-horizontal-142.png)

### Vertical phone layout

![Vertical desktop with the bottom dock and clock](docs/screenshots/desktop-vertical-142.png)

### One window at three widths

| Narrow | Half | Full |
| --- | --- | --- |
| ![A window at narrow width](docs/screenshots/window-narrow-142.png) | ![A window at half width](docs/screenshots/window-half-142.png) | ![A window at full width](docs/screenshots/window-full-142.png) |

### Built-in apps

| Apps | Tunnel |
| --- | --- |
| ![Installed apps with a detail pane](docs/screenshots/app-installedapps-142.png) | ![Tunnel identity and routes](docs/screenshots/app-tunnel-142.png) |

## Download

**Version 1.14.3** (versionCode 11403)

- File: `nestdroid-1.14.3.apk`
- Size: 9,898,749 bytes
- SHA-256: `4c8675b64d193611a855dfc9c28d8e78f171e36753fdfdfab93de1cca285faea`
- [Download the APK](https://github.com/Tripartitus/nestdroid-releases/releases/download/v1.14.3/nestdroid-1.14.3.apk)

## What's new in 1.14.3

- Downloads from guest Android and Wine apps stay inside NestDroid and appear in Files under their own folder, not in the phone's Download folder.
- A finished download is sealed on the same shelf as NestDroid browser downloads.

## Install and update

Open the APK on the phone and allow installs from this source if Android asks.

Every build is signed with the same NestDroid Release key. Version 1.14.3
installs over 1.14.2 and keeps your data.

For later updates, open **Settings › Updates** and press **Check for updates**.
The app reads `latest.json` from
[Tripartitus/nestdroid-updates](https://github.com/Tripartitus/nestdroid-updates),
compares the version code, and checks the download size and SHA-256 before it
installs.

## Made by Cabelotus

NestDroid is made by Cabelotus. If it is useful to you, you can buy me a coffee.

[Buy Me a Coffee](https://buymeacoffee.com/cabelotus)
