---
name: mainfx-bcc-lens-flare-spiked
description: mainfx-bcc-lens-flare-spiked usage notes for the NinoCut MainFX suite.
---

# BCC Lens Flare Spiked

Clean-room BCC Lens Flare Spiked (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_lens_flare_spiked`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Main:** `completion` 0..100% (default 0); `animation` Percent Done|Auto; `source_point_animation` Start -> End (Start -> End|End -> Start|Start|End); `position_start` [0.30,0.35]; `position_end` [0.70,0.65]; `pivot_point` [0.5,0.5]; `flare_scale` 1 (0.1..4x); `flare_intensity` 100 (0..400%); `flare_color` #fff1d0; `flicker_amount` 12 (0..100%); `flicker_speed` 2 (0..20x); `flicker_seed` 1 (0..9999).
- **Polygons Group:** `polygon_color` #ffb86b; `polygon_intensity` 55 (0..300%); `polygon_scale` 1 (0.1..4x); `polygon_count` 3 (0..12); `polygon_shape` Hexagon (Pentagon|Hexagon).
- **Stripe Group:** `stripe_color` #ffe0a8; `stripe_intensity` 55 (0..300%); `stripe_angle` 0 (-360..360 deg); `stripe_length` 100 (0..200%); `stripe_softness` 50 (0..100%).
- **Chroma Fan Group:** `chroma_fan_intensity` 55 (0..300%); `chroma_fan_radial_offset` 25 (0..200%); `chroma_fan_angle` 0 (-360..360 deg); `chroma_fan_scale` 1 (0.1..4x); `chroma_fan_spread` 55 (0..100%); `chroma_fan_density` 55 (0..100%).
- **Color Group:** `brightness_peak` 110; `contrast_peak` 108; `saturation_peak` 106 (0..200%).
- **The Animation Tuning Group:** `flash_ease_in` 0; `flash_ease_mid` 0; `flash_ease_out` 0 (0..100%); `dissolve_duration` 100 (0..100%).

## Presets

Eight presets: `start`, `quarter_spark`, `half_spiked`, `long_axes`, `polygon_ghosts`, `chroma_halo`, `subtle_star`, `full`.

## Clean-room notes

- 26 documented controls/notes in 5 groups plus working controls; no published defaults, ranges, formulas or presets. Defaults, bounds and all flare/ghost/fan equations are clean-room approximations.
- Official prose for Flare Scale Peak / Flare Intensity appears transposed; here `flare_scale` is size, `flare_intensity` is brightness (0 dims to nothing).
- Stripe has no documented position control, so it is centered on the current flare light. Polygon ghost spacing/size/rotation and edge softness use deterministic clean-room values; Pentagons have 5 sides, Hexagons 6.
- `View Ease Curve` (HUD-only) and Continuum shared host controls are omitted. Chroma fan has no color-offset/noise/cycle controls in this effect and uses a full-spectrum wheel blended with Flare Color.

## Fuel notes

Single pass, no buffers/passes. Two nearest base taps (source + to, 8 channel reads). Spiked core, stripe and chroma fan are closed-form, no loops. One bounded loop for Polygons (<= 12 iterations), skipped when count 0 or intensity 0; uses hash1/atan2/hypot/trig/smoothstep, no noise/FBM. Endpoints skip all work. Inside 200M base + 1024 fuel per source pixel.

See README.md for behavior, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_flare_spiked --effect-preset polygon_ghosts --effect-params '{"completion":50}' --effect-input to=shot2.png`.
