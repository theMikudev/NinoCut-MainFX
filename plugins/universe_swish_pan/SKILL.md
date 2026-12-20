---
name: mainfx-universe-swish-pan
description: mainfx-universe-swish-pan usage notes for the NinoCut MainFX suite.
---

# Swish Pan (transition)

Clean-room Universe Swish Pan transition (`com.themikudev.mainfx.universe_swish_pan`). Inputs: implicit `source` (clip A) and required `to` (clip B, role image). Output `rgba8`, same dimensions.

- Animate `completion` 0..100; 0 returns source, 100 returns to exactly. Mid-transition the outgoing clip slides out and the incoming clip slides in along `direction`: Right (B enters from the right), Left, Down, Up.
- `animation` easing: Ease In Out Cubic (default), Ease In Out Quintic, Linear, Ease Out Cubic.
- `maximum_blur` 0..100 (default 40): 9-tap Gauss-Hermite directional blur along the pan axis, sigma = 0.25 * value * sin(pi*progress) px.
- `exposure_boost` 0..5 (default 1): mid-transition gain; 0 darkens to black, 5 brightens up to 5x.
- `background` colour + `background_opacity` 0..100 (default #000000 at 100) fill uncovered areas; opacity 0 = transparent.
- Presets: `pan_right`, `pan_left`, `pan_down`, `pan_up`, `bright_whip`, `light_leak`.
- Clean-room: single shader; 72 bilinear reads/pixel worst case (9 taps x 2 clips x 4 channels); endpoints short-circuit.
