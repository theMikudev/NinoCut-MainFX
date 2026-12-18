---
name: mainfx-cc-grid-wipe
description: mainfx-cc-grid-wipe usage notes for the NinoCut MainFX suite.
---

# CC Grid Wipe

Use `com.themikudev.mainfx.cc_grid_wipe` for blocky tile wipes: pass `--effect-input to=shotB.png` and animate `completion` 0..100. `shape` is Radial, Doors or Rectangle; `center` moves the origin, `rotation` rotates grid and shape, `tiles` (1..128) sets tile count along the longer side, `border` (0..100%) softens the wipe front, and `reverse_transition` swaps direction. Presets: radial_quarter, doors_half, rectangle_rotated, radial_reverse, full.
