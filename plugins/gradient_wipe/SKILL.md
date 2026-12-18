---
name: mainfx-gradient-wipe
description: mainfx-gradient-wipe usage notes for the NinoCut MainFX suite.
---

# Gradient Wipe

Use `com.themikudev.mainfx.gradient_wipe` for luminance-driven wipes: pass `--effect-input to=shotB.png --effect-input gradient=matte.png`. Dark gradient pixels reveal `to` first; set `invert_gradient` for light-first. Animate `completion` 0..100 with ease keyframes. `softness` 0..100 widens the edge; `gradient_placement` supports Stretch Gradient To Fit, Center Gradient and Tile Gradient. The shader cannot read the gradient image's pixel size: leave `gradient_width`/`gradient_height` at 0 when it matches the frame, or set its real size (for example 32x32) to center/tile it. Presets: quarter, half_inverted, tile_half, center_hard, full.
