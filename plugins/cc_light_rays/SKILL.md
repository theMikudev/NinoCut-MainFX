---
name: mainfx-cc-light-rays
description: mainfx-cc-light-rays usage notes for the NinoCut MainFX suite.
---

# CC Light Rays

Use `com.themikudev.mainfx.cc_light_rays` for sun rays, spotlights, glowing bursts, god rays and soft light streaks radiating from a source point over footage (Screen/Add/Lighten) or alone (None).

Key controls:
- `center` (vec2, default [0.5, 0.5]), `radius` (px, default 32; aperture size and ray reach), `intensity` (percent, default 100, 0..1000).
- `warp_softness` 0..100: 0 = sharp distinct radial rays, 100 = wide soft hazy glow.
- `shape`: Round or Square; `direction` rotates the square aperture and its ray pattern (ignored for Round).
- `color_from_source`: on = rays take source colors; off = `color` tint scaled by sampled source luminance.
- `allow_brightening`: on = superlinear boost above Intensity 100 (200% -> 3x); off = linear gain.
- `transfer_mode`: None (rays only), Add, Lighten, Screen (composite rays over the source).

Presets: `soft_white_round`, `golden_sun_screen`, `square_starburst_add`, `soft_haze_lighten`, `crimson_beacon`.

Tips:
- Overlay on footage with `transfer_mode` Screen/Add/Lighten and a bright area near `center`; keep `color_from_source` on to inherit scene colors, or turn it off for a clean colored beacon.
- Animate `intensity` and `warp_softness` for breathing rays; keep `warp_softness` low (0-30) for defined spokes, high (70-100) for haze.
- Output is premultiplied RGBA8 at source dimensions; 16 bilinear taps per pixel.
