---
name: mainfx-vfxs-chromatic-displacement
description: VFX Chromatic Displacement (vfxs__chromatic_displacement) usage notes for the NinoCut MainFX suite.
---

# VFX Chromatic Displacement

Use `com.themikudev.mainfx.vfxs__chromatic_displacement` to refract a layer with another layer's pixels and split colors into a prismatic spectrum. Supply the guiding layer with `--effect-input displacement=<image>`; without it the source layer's own R/G drives the warp. Red = X, Green = Y centered at 0.5 (128 neutral), alpha per `layer_alpha`.

## Quick use

- Presets: `subtle_refraction`, `prism_split`, `warm_glass`, `cool_glass`, `rainbow_haze`, `soft_heat`, `x_stretch_only`.
- Displacement: `displace_amount` (0..300 %, default 0 = neutral), `displace_spread` (0..200 px), `uniform_displacement` (bool), `displace_x` / `displace_y` (-400..400 %, used when Uniform is off).
- Chroma: `spread_chroma` (0..200 %, default 0), `chroma_tint` (-100..100; positive = cooler blue, negative = warmer red), `spread_quality` (int 1..8).
- Map: `map_behavior` = Center Map / Stretch Map to Fit / Tile Map; `layer_alpha` = Use / Ignore / Cut Out; `soften_displacement_layer` 0..50 px (compact 5-tap cross blur pre-pass, zero cost at 0).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA, nearest sampling with edge clamp.

## Notes

- Early-outs: zero vector copies the source; `spread_chroma = 0` uses the 4-tap single-coordinate path; `soften_displacement_layer = 0` skips blur sampling.
- Clean-room approximations: 0.5-centered R/G map convention, per-channel spread coefficients plus closed-form noise for the spectrum, 5-tap cross map blur; vendor ranges/defaults are undocumented, so all defaults/ranges are clean-room choices.
- Fuel: 7 reads/px on active paths (3 map + 4 source; chroma samples R, G and B at channel-shifted coordinates with G/alpha shared), plus 1 noise2 evaluation only when Spread Chroma > 0; the optional soften pass adds 15 nearest map reads/px (0 reads at Soften 0).
