---
name: mainfx-bcc-crash-zoom-dissolve
description: mainfx-bcc-crash-zoom-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Crash Zoom Dissolve

Use `com.themikudev.mainfx.bcc_crash_zoom_dissolve` for a clean-room BCC+ Crash Zoom Dissolve transition: a hump-shaped crash zoom and spin envelope with 5-tap radial motion blur and a 3-wave colored prism, over an underlying cross-dissolve from the outgoing source into the incoming `to` image. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out and bypass zoom/blur/prism/grade).
- Crash Zoom Group: `center` vec2 [0.5, 0.5] (normalized; used when locked); `zoom_delta` 0..10 x (default 2.5); `angle_delta` -360..360 deg (default 15, clockwise); `reverse_zoom_direction` bool false (zoom-out + counterclockwise); `prism_weight` 0..100% (default 35); `short_color` #0000ff, `mid_color` #00ff00, `long_color` #ff0000; `lock_center_start_end` bool false; `center_start` / `center_end` vec2 [0.5, 0.5]; `boost_motion_blur` bool false (x1.8); `motion_blur_amount` 0..100% (default 30).
- Color Correct Group (neutral defaults, active transition only): `hue` -180..180, `saturation` 0..400, `brightness` -100..100, `contrast` 0..400, `gamma` 0.1..4, `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400.
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100% (default 0; mid raises the envelope exponent `(4u(1-u))^(1+mid)`); `dissolve_duration` 0..100% (default 100; smaller concentrates the dissolve in the middle).

## Presets
`crash_in`, `crash_out_reverse`, `off_center_drift`, `prism_wave`, `subtle_push`, `warm_grade`, `full`.

## Notes
- Single pass, nearest sampling only. Active path: 1 zoom tap (8 reads) or 5 radial motion-blur taps (40 reads), plus 3 prism taps (24 reads) when Prism Weight * env > 0; max 64 nearest reads per pixel. 0/100 completion skip everything.
- Clean-room approximations: motion blur is a 5-tap radial smear (visible taps at large Zoom Delta); prism is a three-wave radial dispersion with tint chips and leaves alpha untouched; scale is linear in zoom space. Defaults/ranges are MainFX choices. Details are in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_crash_zoom_dissolve --effect-preset crash_in --effect-params '{"completion":50}' --effect-input to=shot2.png`.
