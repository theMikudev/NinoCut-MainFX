---
name: mainfx-cc-scale-wipe
description: mainfx-cc-scale-wipe usage notes for the NinoCut MainFX suite.
---

# CC Scale Wipe

Use `com.themikudev.mainfx.cc_scale_wipe` for scale/swipe transitions. Required input `to` (`--effect-input to=<image>`). `scale` 0..200%: 100 = source only (identity), 0 = to only; animate 100 -> 0 to wipe the source away along `direction` (degrees; 0 = horizontal, 90 = vertical) about `center` (normalized vec2). Values above 100 magnify the source. Presets: half_horizontal, quarter_vertical, diagonal_zoom, zoom_in, fully_revealed.
