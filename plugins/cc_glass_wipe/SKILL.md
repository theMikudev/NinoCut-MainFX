---
name: mainfx-cc-glass-wipe
description: mainfx-cc-glass-wipe usage notes for the NinoCut MainFX suite.
---

# CC Glass Wipe

Use `com.themikudev.mainfx.cc_glass_wipe` for gradient-driven glassy melt transitions. Requires TWO inputs: `--effect-input to=<image>` and `--effect-input gradient=<image>`. Animate `completion` 0..100%: dark gradient pixels reveal `to` first. `softness` (0..100 px) blurs the gradient map and widens the reveal band; `displacement_amount` (0..500 px) refracts the remaining source along the gradient direction. Presets: quarter, half, soft_glass, no_displacement, full.
