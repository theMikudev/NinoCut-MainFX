---
name: mainfx-cc-burn-film
description: mainfx-cc-burn-film usage notes for the NinoCut MainFX suite.
---

# CC Burn Film

Use `com.themikudev.mainfx.cc_burn_film` for a procedural film burn/melt look. Keyframe `burn` 0..100% (default 0 = untouched source, 100 = fully burnt); `center` normalized vec2 (default [0.5,0.5]) is where burning begins; `random_seed` (default 0) picks the burn pattern; `radius` 0.5..2.0 (default 0.8) sets burn reach; `burn_color` is the charred color, `ember_color`, `glow_width` (0.02..0.6) and `glow_intensity` (0..3) shape the ember ring; `blend` 0..100% mixes back to the original (default 100). Presets: subtle_burn, ember, half_burnt, heavy_burn, full_burn, off_center, cool_seed.
