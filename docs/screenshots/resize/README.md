# Window and dock screenshots (1.14.2)

These images were captured on an Android 11 emulator at 1280 × 720 and in
portrait at 720 × 1280. Each window was opened, resized to a narrow and a half
width, then maximized. Nothing is cropped.

## Fixes in 1.14.2, before and after

| What changed | Before | After |
| --- | --- | --- |
| Installed Apps: the OPEN label was hard to read and the button was cut off | `before-installedapps-open.png` | `after-installedapps-open.png` |
| Portrait dock: the last app was cut at the right end | `before-portrait-dock.png` | `after-portrait-dock.png` |
| Tunnel at a narrow width: values wrapped past the card edge | `before-tunnel-narrow.png` | `after-tunnel-narrow.png` |

The "before" files are from the previous build. The "after" files are from
1.14.2.

## Windows at three widths

| Window | Narrow | Half | Full |
| --- | --- | --- | --- |
| Wine | one card | one card | two cards |
| Container | one card | one card | two cards |
| Minecraft | one column | one column | two columns |
| Trinity | one card | two cards | three cards |
| Security | tab row | tab row | rail and cards |
| Vault | one card | one card | one card |
| Sandbox | short table rows | short table rows | two cards |
| Tunnel | stacked values | stacked values | two cards |
| Installed Apps | list only | list only | list and detail |

Each window lays out its content again while you drag its edge, not only after
you let go.
