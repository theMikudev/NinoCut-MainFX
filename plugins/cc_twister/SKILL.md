---
name: mainfx-cc-twister
description: mainfx-cc-twister usage notes for the NinoCut MainFX suite.
---

# CC Twister

Use `com.themikudev.mainfx.cc_twister` for swirl/twist transitions: pass `--effect-input to=shotB.png` and animate `completion` 0..100. Documented controls: `center` (normalized origin), `axis` (twist axis angle in degrees), `shading` (light/shadow depth). NinoCut tuning: `twist_angle` 0..1440 (peak swirl), `twist_radius` (reach, 1 = half the shorter side), `shading_strength`, `wipe_softness`. Presets: quarter, half_shaded, offcenter_axis90, unshaded_wide, full. Endpoints are exact source/to; see README for formulas and approximations.
