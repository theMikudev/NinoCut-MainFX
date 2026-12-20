---
name: mainfx-bcc-lens-flash
description: mainfx-bcc-lens-flash usage notes for the NinoCut MainFX suite.
---

# BCC Lens Flash

Clean-room BCC Lens Flash (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_lens_flash`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Main:** `completion` 0..100% (default 0); `animation` Percent Done|Auto; `source_point_animation` Start -> End (Start -> End|End -> Start|Start|End); `position_start` [0.22,0.38]; `position_end` [0.78,0.62]; `flare_intensity` 100 (0..400%); `flare_scale` 1 (0.1..4x); `flare_color` #fff1d0; `flicker_amount` 12 (0..100%); `flicker_speed` 2 (0..20x); `flicker_seed` 1 (0..9999); `ring_intensity` 55 (0..300%); `ring_radius` 35 (0..200%); `ring_color` #9fd8ff.
- **Rays Group:** `rays_intensity` 85 (0..400%); `rays_scale` 1 (0.1..4x); `rays_color` #ffd7a0; `rays_width` 22 (0..100%); `rays_count` 14 (3..64); `rays_type` Spreading (Straight|Spreading); `shimmer_amount` 25 (0..100%); `shimmer_speed` 2 (0..20x).
- **Chroma Fan Group:** `chroma_fan_intensity` 55 (0..300%); `chroma_fan_scale` 1 (0.1..4x); `chroma_fan_spread` 55 (0..100%); `chroma_fan_density` 55 (0..100%); `chroma_fan_angle` 0 (-360..360 deg); `chroma_fan_radial_offset` 25 (0..200%); `chroma_fan_noise` 20 (0..100%); `chroma_fan_color_offset` 6 (0..10); `chroma_fan_cycle` 2 (0.25..8x).
- **Lens Spots Group:** `lens_spots_on` true; `lens_spot_count` 8 (0..32); `lens_spots_intensity` 55 (0..300%); `lens_spots_brightness` 100 (0..300%); `illumination_radius` 60 (0..200%); `radius_falloff` 45 (0..100%); `lens_spots_shape` Circle (Circle|Polygon|Orbs Texture); `polygon_sides` 6 (3..12); `polygon_roundness` 35 (0..100%); `outline_intensity` 45 (0..300%); `outline_thickness` 12 (0..100%); `outline_feathering` 35 (0..100%).
- **Color Group:** `brightness_peak` 110; `contrast_peak` 108; `saturation_peak` 106 (0..200%).
- **The Animation Tuning Group:** `flash_ease_in` 0; `flash_ease_mid` 0; `flash_ease_out` 0; `dissolve_duration` 100.

## Presets

Nine presets: `start`, `quarter_glow`, `half_lens_flash`, `spreading_star`, `straight_rays`, `rainbow_fan`, `orb_spots`, `warm_reverse`, `full`.

## Clean-room notes

- 39 documented controls/notes in 5 groups plus working controls; no published defaults, ranges, formulas or presets. Defaults, bounds and all flare geometry/light equations are clean-room approximations.
- The official prose for Flare Intensity and Flare Scale appears transposed; this plugin follows the control names: intensity = brightness, scale = size.
- `View Ease Curve` (HUD-only) and Continuum shared host controls are omitted. Chroma fan cycle uses inverse ring frequency (smaller = more rings) per documentation note; ray color blends 50% with Flare Color.
- Lens Spots are bounded to 32; Orbs Texture uses direct noise2/bubble pattern; outlines are Gaussian rings.

## Fuel notes

Single pass, no buffers/passes. Two nearest base taps (source + to, 8 channel reads). Core, ring, rays and chroma fan are closed-form, no loops. One bounded loop for Lens Spots (<= 32 iterations) skipped when disabled, count 0, or zero intensity+outline. Endpoints skip all work. Inside 200M base + 1024 fuel per source pixel.

See README.md for behavior, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_flash --effect-preset spreading_star --effect-params '{"completion":50}' --effect-input to=shot2.png`.
