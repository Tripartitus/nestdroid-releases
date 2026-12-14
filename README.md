# NestDroid releases

Signed release builds of **NestDroid**, an Android sandbox + encrypted tunnel with a Lumen OS
desktop shell, an app container, an encrypted vault, a firewall and a strict no-log policy.

**Latest: NestDroid 1.13.9** — [download the APK](https://github.com/Tripartitus/nestdroid-releases/releases/download/v1.13.9/nestdroid-1.13.9.apk) ·
[release notes](https://github.com/Tripartitus/nestdroid-releases/releases/tag/v1.13.9) ·
SHA-256 `31b3c37536e3301973d1f9097693872177389157ae7254b86aefcd6c9e826b89` · 9,879,825 bytes

**This repository contains only release binaries and screenshots.** No source code, build scripts
or mapping files are published here. Every download is a finished, signed APK.

![NestDroid desktop, dark theme](docs/screenshots/02-desktop-dark.png)

## What's inside

- **Lumen OS desktop** — a thumb-first shell: a skylight hero with the clock and telemetry in the
  viewing area, a scrolling launch deck and floating dock in the thumb zone, a Start bottom sheet
  with thumb-zone search, a radial long-press quick menu, floating windows and light/dark themes.
- **Horizon wallpaper** — a procedural retro-futurist dawn (banded sun, perspective grid, star
  field, scanlines) that follows the accent, with Bloom, Midnight and Aurora presets.
- **Built-in apps** — Files, Notes, Media, Terminal, Browser, Vault, Calculator, Clock and Minesweeper.
- **Sandbox and container** — isolated guest engine, virtual APK space, sealed file imports.
- **Wine and handheld** — Windows-program runtime and Game Boy / DS emulation.
- **Security** — encrypted vault, firewall, traffic monitor, TLS guard and a strict no-log policy.
- **WireGuard tunnel** — WARP or imported configs, with host-mediated egress.

## Screenshots

All screenshots are 1080 × 1920 captures from an API 28 device, in the dark and light palettes. The
shell shots — both desktops, Start, its ranked fuzzy search, the radial quick ring and quick
settings — were re-captured on the 1.12.9 build, where the dock orb, the ring's START node and the
boot mark all carry the Lumen atom. The app shots are from 1.12.8; those windows are unchanged.

### Desktop and shell

| | |
| --- | --- |
| ![Lock screen](docs/screenshots/01-lock-screen.png) | ![Desktop, dark theme](docs/screenshots/02-desktop-dark.png) |
| **Lock screen** — local admin account, clock and one-tap unlock. | **Desktop, dark** — skylight hero, launch deck and floating dock. |

| | |
| --- | --- |
| ![Start menu](docs/screenshots/03-start-menu.png) | ![Search](docs/screenshots/21-search.png) |
| **Start menu** — a bottom sheet: pinned grid, recents, search in the thumb zone. | **Search** — apps stay visible under an Apps header, above settings and actions. |

| | |
| --- | --- |
| ![Quick ring](docs/screenshots/22-quick-ring.png) | ![Settings](docs/screenshots/04-settings-dark.png) |
| **Lumen Ring** — long-press the wallpaper or Start for five radial targets. | **Settings** — appearance, wallpaper, desktop and dock. |

Light theme keeps the same layout over a pale dawn:

| | |
| --- | --- |
| ![Desktop, light theme](docs/screenshots/10-desktop-light.png) | ![Start menu, light theme](docs/screenshots/20-start-menu-light.png) |
| **Desktop, light** — the Horizon wallpaper follows the accent. | **Start menu, light** — the same sheet in light mode. |

![Settings, light theme](docs/screenshots/11-settings-light.png)

The animated rainbow accent can cycle the interface, the wallpaper, or both. Chrome surfaces read
the hue at draw time, so the dock, launch boards, hero chips, quick tiles and window frames move
together:

| | |
| --- | --- |
| ![Rainbow accent](docs/screenshots/24-rainbow.png) | ![Quick settings](docs/screenshots/25-quick-settings.png) |
| **Rainbow accent** — the shell and the wallpaper follow one wheel. | **Quick settings** — on tiles carry the live accent; off tiles stay neutral. |

### Built-in apps

Windows use the glass caption bar: app mark, name and runtime, then full screen, minimize,
maximize and close, with the workspace pill on the status strip.

| | |
| --- | --- |
| ![Browser](docs/screenshots/05-browser.png) | ![Notes](docs/screenshots/06-notes.png) |
| **Browser** — secure address pill, content blocker and offline start page. | **Notes** — sealed editor; notes are encrypted before they touch disk. |
| ![Calculator](docs/screenshots/07-calculator.png) | ![Files](docs/screenshots/13-files.png) |
| **Calculator** — themed keypad, history and tap-to-copy results. | **Files** — sealed downloads and vault objects in one browser. |

### Security and storage

| | |
| --- | --- |
| ![Security](docs/screenshots/09-security.png) | ![Vault](docs/screenshots/12-vault.png) |
| **Security** — firewall, TLS guard, traffic ledger and surveillance tools. | **Vault** — AES-256-GCM objects sealed by the device keystore. |
| ![Clock](docs/screenshots/08-clock.png) | ![Container](docs/screenshots/15-container.png) |
| **Clock** — clock, stopwatch and countdown timer. | **Container** — virtual package space and encrypted file imports. |

### Sandbox, Wine and handheld

| | |
| --- | --- |
| ![Terminal](docs/screenshots/14-terminal.png) | ![Sandbox](docs/screenshots/16-sandbox.png) |
| **Terminal** — Linux-style console inside the isolated guest. | **Sandbox** — engine status, virtual device and reset controls. |
| ![Wine](docs/screenshots/17-wine.png) | ![Handheld](docs/screenshots/18-handheld.png) |
| **Wine** — Windows runtime channel, graphics and controller diagnostics. | **Handheld** — Game Boy / DS emulator with on-screen controls. |

### Network

![Tunnel](docs/screenshots/19-tunnel.png)

**Tunnel** — WireGuard / WARP status and custom gateway.

## Download

**NestDroid 1.13.9** is the current published build: it is the APK attached to the v1.13.9
release. The app's own updater reads the newest version from
[Tripartitus/nestdroid-updates](https://github.com/Tripartitus/nestdroid-updates).

- **From Releases:** [`nestdroid-1.13.9.apk`](https://github.com/Tripartitus/nestdroid-releases/releases/download/v1.13.9/nestdroid-1.13.9.apk)
- **Release page:** [NestDroid 1.13.9](https://github.com/Tripartitus/nestdroid-releases/releases/tag/v1.13.9)

| Version | APK | SHA-256 | Size |
| --- | --- | --- | --- |
| 1.13.9 | `nestdroid-1.13.9.apk` | `31b3c37536e3301973d1f9097693872177389157ae7254b86aefcd6c9e826b89` | 9,879,825 bytes |
| 1.13.8 | `nestdroid-1.13.8.apk` | `c5b42d8e5f485faa3c7d0539909f708dc49ab618194e9bfcd1feb9c3d88bcc82` | 9,880,481 bytes |
| 1.12.9 | `nestdroid-1.12.9.apk` | `68aa7e8f7fcd64841b07bfffa5391b7baec3537a667a039a778ea28e59bc4c1b` | 9,852,341 bytes |
| 1.12.8 | `nestdroid-1.12.8.apk` | `f50ec25e20c2262c8cb552969c09746f9fd3d148501a4f727cd9c4ecee38c23a` | 9,849,608 bytes |
| 1.6.89 | `nestdroid-1.6.89.apk` | `2f176e648c053a847d135fb45f6aede58d929791c68103eb04c1159f0d8d5c63` | 9,783,204 bytes |

Verify the download before installing:

```sh
sha256sum nestdroid-1.13.9.apk
```

## Install

1. Allow installs from this source on the device (Android will offer it the first time).
2. Open the APK and confirm the install. NestDroid targets API 28 and runs on Android 8.0 and newer.
3. On first launch, create the local administrator account. It stays on the device; nothing is
   registered online.

## What the release build is

- **Signed release variant:** R8-obfuscated app classes, shrunk resources, `android:debuggable="false"`
  in the merged manifest. Debug builds are never uploaded.
- **No logging:** log call sites are stripped at build time and a compile-time switch pins the no-log
  policy to strict, whatever the Settings toggle says. The diagnostics export is disabled in this build.
- **Persistent sessions:** browser cookies (site logins), encrypted downloads, imported Wine programs
  and handheld battery saves survive restarts, locking and shutdown.
- **A real reset:** Sandbox → RESET erases the account, vault, cookies, preferences, caches and the
  guest snapshot, then closes the app — the next launch is a fresh install.

## Notes

- The container is built on BCore (Apache-2.0); its license notice is bundled in the app.
- NestDroid is local-only: no analytics, no accounts on a server, no telemetry.
- Every APK from 1.13.7 on is signed with the same fixed release key, so a new version installs over
  the old one and keeps the saved data. Verify the checksum above, and only install builds published
  on this page.

## Source

The NestDroid source code is not published. It is kept in a private repository, so this public
repository holds only app information, screenshots and signed APKs. Every APK is attached to its
`v<version>` release.

---

NestDroid is developed by **Cabelotus**.
