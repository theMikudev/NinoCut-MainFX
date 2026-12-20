---
name: mainfx-bcc-damaged-tv-dissolve
description: mainfx-bcc-damaged-tv-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Damaged TV Dissolve

Use `com.themikudev.mainfx.bcc_damaged_tv_dissolve` for a clean-room BCC Damaged TV Dissolve transition imitating a weak CRT video signal between source and `to`. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass all breakup effects).
- Damage: `roll_offset` -500..500 px (default 120, vertical roll at peak); `edge_distortion_amount` -500..500 px (default 80, horizontal tearing); `edge_shape` Noise | Triangle | Sawtooth (default Noise); `edge_jaggedness` 0..100% (default 40); `static_amount` 0..100% (default 35); `static_size` int 1..20 px (default 2); `degraded_color` 0..100% (default 50, desaturation); `interference` 0..100% (default 35); `brightness_adjust` -100..100% (default 0); `contrast_adjust` 0..200% (default 100).
- Chromatic Aberration: `ca_intensity` 0..100% (default 30); `ca_shift_amount` 0..100 px (default 6); `ca_smoothness` 0..100% (default 50; single hard tap at 0, three averaged taps otherwise).
- Scanline Control: `scanline_thickness` 0..20 px (default 2.5); `scanline_spacing` 1..100 px (default 6); `scanline_smoothness` 0..100% (default 40); `scanline_alpha` 0..100% (default 30).
- Color: `brightness_peak` -100..100% (default 0); `contrast_peak` 0..100% (default 0) — midpoint-peaked additions to the Damage grade controls.
- Animation Tuning: `damage_ease_in`, `damage_ease_mid`, `damage_ease_out` 0..100% (default 0); `dissolve_roll_duration` 0..100% (default 100, centered dissolve/roll duration).

## Presets
`signal_breakup`, `vhold_roll`, `tri_tear`, `scanline_soft`, `midpoint_flash`, `full`.

## Notes
- Single pass, no extra passes, nearest sampling only. Base 2 nearest RGBA taps; optional CA loop of 1 (smoothness 0) or 3 iterations x 4 channel taps; direct static/interference/grade/scanline math. Early-outs 0/100 skip all taps. Bounded constant per-pixel fuel.
- Clean-room approximations: tear shapes, static hash, interference bands, 3-tap CA, scanline mask, grade formulas and ease curves are original MainFX choices; `edge_shape` combines the documented Edge Shapes entries; Adjust and Peak controls sum under the midpoint damage envelope; View Ease Curve and shared host controls are omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_damaged_tv_dissolve --effect-preset signal_breakup --effect-params '{"completion":50}' --effect-input to=shot2.png`.
