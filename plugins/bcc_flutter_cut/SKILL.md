---
name: mainfx-bcc-flutter-cut
description: mainfx-bcc-flutter-cut usage notes for the NinoCut MainFX suite.
---

# BCC+ Flutter Cut

Use `com.themikudev.mainfx.bcc_flutter_cut` for a clean-room BCC+ Flutter Cut: a strobe-like flutter between outgoing and incoming frames with optional solid-color frame groups and visual treatments. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass everything).
- Outgoing Clip Settings Group: `outgoing_start_frames` 1..60 (2), `outgoing_end_frames` 1..60 (4), `outgoing_acceleration` 1..8 (1), `outgoing_fadeout` 0..100 (0).
- Incoming Clip Settings Group: `incoming_start_frames` 1..60 (2), `incoming_end_frames` 1..60 (4), `incoming_acceleration` 1..8 (1), `incoming_fadein` 0..100 (0).
- Colors Group: `color1` (#ffffff), `color1_frames` 0..30 (0), `color1_order` Before Incoming | After Incoming | After Outgoing | After Both | Off (Before Incoming); `color2` (#000000), `color2_frames` 0..30 (0), `color2_order` (Off). Color 1 precedes Color 2 in a slot.
- Effects Group: `effect_type` Off | Directional Blur | Film Grunge | Invert | Invert Monochrome | Monochrome | Video Glitch | X Ray (Off), `effect_target` Outgoing | Incoming | Both | Custom Pattern (Both), `effect_amount` 0..100 (100), `normal_frames_before` / `effect_frames` / `normal_frames_after` 0..60 (0/2/0; gating for Custom Pattern).
- Directional Blur Group: `db_direction` -180..180 deg (0), `db_blur` 0..100 (20; 0..8% of min frame dimension, 5 taps).
- Video Glitch Group: `glitch_seed` 0..9999 (0), `glitch_intensity` 0..100 (50). Film Grunge Group: `grunge_randomize` 0..100 (50).
- Motion Blur Group: `mb_enable` (false), `mb_shutter_angle` 0..360 (180), `mb_shutter_phase` -180..180 (0), `mb_samples` 1..16 (4; effective loop capped at 4).
- Color Correct Group (envelope-weighted): `hue` -180..180, `saturation` 0..400 (100), `brightness` -100..100, `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400 (100).
- Animation Tuning Group: `ease_in`, `ease_out` 0..100 (0).

## Presets
`half_default`, `half_fast_cut`, `half_color_cuts`, `half_invert`, `half_xray`, `half_glitch`, `half_dir_blur`, `half_grunge`, `custom_pattern`, `soft_fades`, `full`.

## Notes
- Single shader pass, no buffers, nearest sampling, bounded loops (motion blur <= 4 samples, directional blur 5 taps). Bounded fuel, inside the host budget.
- Clean-room approximations: cycle math, color slot mapping, effect formulas, fade curves, motion-blur sampling (averages selections before treatment; Samples capped at 4) and numeric defaults/ranges are MainFX choices; OSC Enable, GPU Rendering and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_flutter_cut --effect-preset half_color_cuts --effect-params '{"completion":50}' --effect-input to=shot2.png`.
