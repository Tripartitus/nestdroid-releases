# Window resize proof (1.14.2)

## 1.14.2 fixes, before and after

| Fix | Before | After |
| --- | --- | --- |
| Installed Apps OPEN button: white text on a light accent fill read as an empty bar, half past the fold | `before-installedapps-open.png` | `after-installedapps-open.png` |
| Portrait dock: the last app was cut at the right end | `before-portrait-dock.png` | `after-portrait-dock.png` |
| Tunnel at 190 dp: values wrapped to the left edge of the card | `before-tunnel-narrow.png` | `after-tunnel-narrow.png` |

Measured after the fix:

- **OPEN button.** The fill is the accent darkened only when neither label
  colour reaches 4.5:1; the label is chosen from that exact fill. The two
  actions are pinned at the foot of the detail card and no longer cross the
  window fold.
- **Portrait dock.** 360 dp: Start 44 dp, six 25 dp app cells, 34 dp tray
  cells, clock on one line. Every app is whole and the clock is visible.
- **Tunnel.** Below 340 dp each label sits on its own line and every value line
  is indented two spaces and wrapped at 24 characters; the longest IPv6 value
  stays inside the card.

Captured on an Android 11 emulator at 1280 × 720 (320 dpi, app area 1184 × 720,
592 × 360 dp). Each window was opened, dragged by its right edge to a narrow and
a half width, then maximized. Nothing is cropped in these files.

## Taskbar, before and after

| Measure | 1.14.0 | 1.14.1 |
| --- | --- | --- |
| Rail width | 136 px (68 dp) | 144 px (72 dp) |
| Icon cell | 108 px (54 dp) | 88 px (44 dp) on a 360 dp-tall screen |
| Gap to screen edge | 8 dp, left and right in the dock | 8 dp on all four rail edges |
| Clock, date, status | hidden in horizontal | clock 11 sp on one line, battery above it |
| App strip height | 254 dp, sixth button clipped | one column, every button whole |

`desktop-horizontal-before.png` is the 1.14.0 desktop. `desktop-horizontal-after.png`
and `desktop-vertical-after.png` are 1.14.1.

## Windows

| Window | Narrow | Half | Full |
| --- | --- | --- | --- |
| Notes | 174 dp, list only | 298 dp, list and editor | 544 dp, split |
| Calculator | 198 dp, one column | 462 dp, history beside keypad | 544 dp, split |
| Clock | 285 dp, tab row, one line each | 410 dp, tabs on the left rail | 544 dp, rail |
| Files | 180 dp, list only | 420 dp, list and preview | 544 dp, split |
| Music | 295 dp, player only | 420 dp, player and library | 544 dp, split |
| Settings | 340 dp, tabs on top | 340 dp, tabs and panel | 544 dp, list and panel |
| Wine | 190 dp, one card | 300 dp, one card | 544 dp, two cards |
| Container (guest Android) | 190 dp, one card | 285 dp, one card | 544 dp, two cards |
| Minecraft | 190 dp, one column | 280 dp, one column | 544 dp, two columns |
| Trinity | 190 dp, one card | 285 dp, two cards | 544 dp, three cards |
| Security | 190 dp, tab row | 300 dp, tab row | 544 dp, rail and cards |
| Vault | 190 dp, one card | 300 dp, one card | 544 dp, one card |
| Sandbox | 190 dp, short table rows | 300 dp, short table rows | 544 dp, two cards, full table |
| Tunnel | 190 dp, one card | 300 dp, one card | 544 dp, two cards |
| Installed Apps | 190 dp, list only | 300 dp, list only | 544 dp, list and detail |

Each window re-lays out during the drag, not only after it ends.

## Fixes from this pass

- Card columns now need two or three minimum-width cards before they split.
  A 300 dp page used to hold two 144 dp cards; it now stays one column.
- A single-card page (Vault) no longer sits in a card flow that leaves half the
  frame empty; the card keeps the full page width.
- A window page is remeasured on every frame change, so cards fill a maximized
  frame instead of keeping the width of the previous size.
- Window captions below 260 dp hide the fullscreen and minimize controls, and
  below that the runtime subtitle, so the app name is never cut.
- The Sandbox table switches to short label/value lines below 480 dp instead of
  wrapping its value column at the left margin.
