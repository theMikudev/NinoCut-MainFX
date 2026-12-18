---
name: mainfx-color-balance
description: mainfx-color-balance usage notes for the NinoCut MainFX suite.
---

# Color Balance

Use `com.themikudev.mainfx.color_balance` for RGB tonal color casts (AE "Color Balance", not HLS).

- Nine floats in -100..100: `shadow_red/green/blue`, `midtone_red/green/blue`, `highlight_red/green/blue` (default 0). Positive red adds red to that tonal range; negative removes it.
- `preserve_luminosity` (bool, default true) rescales channels so pixel HSL lightness stays constant; disable for stronger, brighter casts.
- Presets: `warm_midtones`, `cool_shadows`, `warm_highlights`, `teal_orange`, `cross_process`.
- Example: `--effect-params '{"shadow_blue":20,"shadow_red":-10,"highlight_red":15}'`.
- All balance sliders are animatable; alpha is preserved.
