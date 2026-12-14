# Window resize proof (1.14.1)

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

Each window re-lays out during the drag, not only after it ends.
