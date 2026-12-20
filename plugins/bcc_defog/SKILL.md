---
name: mainfx-bcc-defog
description: mainfx-bcc-defog usage notes for the NinoCut MainFX suite.
---

# BCC+ DeFog

Use `com.themikudev.mainfx.bcc_defog` to remove fog, mist or optical diffusion and recover contrast/color in flat footage.

- `defog` (0..100, default 50) sets fog-removal strength; `color` (default #ffffff) is the fog tint being subtracted.
- `vanishing_point` (vec2, default [0.5, 0.5]) centers radial removal: strongest at the point, fading to the edges. `min_depth` / `max_depth` (0..100, defaults 25/100) set removal strength for darker and brighter areas respectively.
- Color Correct Group: `hue` (-180..180 deg), `saturation` (-100..100), `brightness` (-100..100), `contrast` (-100..100), `gamma` (-100..100), `temperature` (positive cooler/bluer, negative warmer/redder), `cyan_magenta` (positive magenta, negative cyan), `red`, `green`, `blue`.
- `mix_with_original` (0..100, default 0 = full effect) blends back to the untouched source. Presets: `neutral`, `light_haze`, `clean_daylight`, `dense_fog`, `off_center_mist`, `colored_fog`, `warm_clear`, `cool_clean`, `rgb_grade`, `half_mix`.
- `gpu_rendering` is parity-only. Alpha is preserved and RGB is processed unpremultiplied. The inversion curve is a clean-room approximation, not pixel-identical to Continuum.
