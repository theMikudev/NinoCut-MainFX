---
name: mainfx-videocopilot-heat-distortion
description: mainfx-videocopilot-heat-distortion usage notes for the NinoCut MainFX suite.
---

# VC Heat Distortion

Use `com.themikudev.mainfx.videocopilot_heat_distortion` for heat-haze ripples, mirage shimmer and wind-blown refraction.

- Distortion group: `distortion` 0..200 px at 1080p (default 45; scaled by `height/1080`), `rise` 0..100% (upward bias, default 35).
- Heat Noise group: `noise_scale` 4..600 px (default 90), `detail` 1..6 octaves (default 3), `speed` -5..5 evolution per second (default 1).
- Wind group: `wind` -100..100% (default 25), `wind_direction` -180..180 degrees (default 0 = right).
- Heat Haze group: `heat_haze` 0..100% blends a warm veil over the refracted image (default 15). `seed` 0..9999 (static) picks a different noise pattern.
- Optional input `mask` (role matte, not required): straight luma scales distortion and haze; absent = full effect.
- Presets: `desert_road`, `campfire`, `hot_hood`, `wind_swept`, `subtle_shimmer`, `hazy_mirage`.
- Animate `distortion`, `rise`, `noise_scale`, `detail`, `speed`, `wind`, `wind_direction`, `heat_haze`; `seed` is static.
- Clean-room note: the vendor documents only the feature list (heat noise, distortion, haze, advanced noise control, wind), not controls or algorithms; formulas and ranges are approximations (see README.md).
- Performance/fuel: single pass, 3 bounded `fbm2` evaluations + 1 bilinear source tap (+1 optional mask tap); early-outs when distortion and haze are zero. Stays within the `min(2e9, 2e8 + width*height*1024)` fuel budget at 1080p; keep `detail` moderate for speed.
