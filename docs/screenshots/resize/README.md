# Window and dock proof (1.14.2)

Captured on an Android 11 emulator at 1280 × 720 (320 dpi, app area 1184 × 720,
592 × 360 dp) and in portrait at 720 × 1280 (360 × 640 dp). Each window was
opened, dragged by its right edge to a narrow and a half width, then maximized.
Nothing is cropped in these files.

## Fixes in 1.14.2, before and after

| Fix | Before | After |
| --- | --- | --- |
| Installed Apps OPEN button: the label was lost on the light end of the accent gradient and the button crossed the fold | `before-installedapps-open.png` | `after-installedapps-open.png` |
| Portrait dock: the last app was cut at the right end | `before-portrait-dock.png` | `after-portrait-dock.png` |
| Tunnel at 190 dp: values wrapped back to the left card edge | `before-tunnel-narrow.png` | `after-tunnel-narrow.png` |

The "before" files are from the previous build; the "after" files are from
1.14.2.

## Windows at three widths

| Window | Narrow | Half | Full |
| --- | --- | --- | --- |
| Wine | 190 dp, one card | 300 dp, one card | 544 dp, two cards |
| Container | 190 dp, one card | 285 dp, one card | 544 dp, two cards |
| Minecraft | 190 dp, one column | 280 dp, one column | 544 dp, two columns |
| Trinity | 190 dp, one card | 285 dp, two cards | 544 dp, three cards |
| Security | 190 dp, tab row | 300 dp, tab row | 544 dp, rail and cards |
| Vault | 190 dp, one card | 300 dp, one card | 544 dp, one card |
| Sandbox | 190 dp, short table rows | 300 dp, short table rows | 544 dp, two cards |
| Tunnel | 190 dp, stacked values | 300 dp, stacked values | 544 dp, two cards |
| Installed Apps | 190 dp, list only | 300 dp, list only | 544 dp, list and detail |

Each window re-lays out during the drag, not only after it ends.

## Measured after the fixes

- **Portrait dock, 360 dp.** Start 44 dp, six 25 dp app cells, 34 dp tray
  cells, clock on one line. Every app is whole and the clock is visible.
- **Dock floor.** `DockCells` returns 48 dp at most and 24 dp at least; six
  whole cells fit 360 dp beside the tray.
- **Accent label.** The label is chosen from the button fill. The fill is
  darkened only when neither black nor white reaches 4.5:1 on it.
- **Tunnel.** Below 340 dp each label is on its own line, values are indented
  two spaces and wrapped at 24 characters.
