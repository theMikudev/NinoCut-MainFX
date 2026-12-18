---
name: mainfx-cc-radial-scalewipe
description: mainfx-cc-radial-scalewipe usage notes for the NinoCut MainFX suite.
---

# CC Radial ScaleWipe

Use `com.themikudev.mainfx.cc_radial_scalewipe` for radial zooming transitions with a folded front. Required input `to` (`--effect-input to=<image>`); animate `completion` 0..100%. `center` (normalized vec2) moves the origin; `reverse_transition`=true flips direction to close inward from the outer edge. Normal: `to` opens inside radius p with a 0.15 band; remaining source is zoomed by z = 1 + 0.5*p. Presets: center_quarter, center_half, center_half_reverse, offset_three_quarter, full.
