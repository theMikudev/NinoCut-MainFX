---
name: mainfx-cc-light-wipe
description: mainfx-cc-light-wipe usage notes for the NinoCut MainFX suite.
---

# CC Light Wipe

Use `com.themikudev.mainfx.cc_light_wipe` for luminous transitions: pass `--effect-input to=shotB.png` and animate `completion` 0..100. `shape` is Radial, Doors or Rectangular; `center` moves the origin; `direction` orients Doors/Rectangular (ignored by Radial); `intensity` 0..5 scales the glow band; `color_from_source` samples the outgoing layer color, otherwise `color` is used; `reverse_transition` swaps direction. Presets: radial_glow, doors_warm, rect_cyan_reverse, source_color, full.
