---
name: mainfx-bcc-cross-zom-dissolve
description: mainfx-bcc-cross-zom-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Cross Zom Dissolve

Use `com.themikudev.mainfx.bcc_cross_zom_dissolve` for a clean-room BCC+ Cross Zom Dissolve (Cross Zoom Dissolve) transition: the outgoing source zooms in around its center while the incoming `to` image resolves from zoomed-in down to full frame, timed by Zoom Overlap and blended by an underlying dissolve. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out and bypass zoom/blur/grade).
- Cross Zoom Group: `master_zoom` 0..10 x (default 1, multiplies both zooms); `outgoing_zoom` 0..10 x (default 3, outgoing scale 1 -> 1 + master*outgoing); `incoming_zoom` 0..10 x (default 3, incoming scale 1 + master*incoming -> 1); `outgoing_aspect`, `incoming_aspect` -90..100 % (area-preserving horizontal stretch); `zoom_overlap` 0..100 % (default 60; 0 = consecutive halves, 100 = simultaneous full span); `lock_centers_to_outgoing` bool false; `outgoing_zoom_center`, `incoming_zoom_center` vec2 [0.5, 0.5]; `edge_mode` Transparent | Repeat | Reflect (default Repeat); `enable_motion_blur` bool false; `shutter_angle` 0..360 deg (default 180).
- Color Correct Group (neutral defaults, active transition only): `hue` -180..180, `saturation` 0..400, `brightness` -100..100, `contrast` 0..400, `gamma` 0.1..4, `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400.
- Animation Tuning Group: `lock_ease_to_outgoing` bool false; `outgoing_ease_in`, `outgoing_ease_out`, `incoming_ease_in`, `incoming_ease_out` 0..100% (default 0); `dissolve_duration` 0..100% (default 100; smaller concentrates the dissolve in the middle).

## Presets
`classic_cross`, `simultaneous_motion`, `consecutive`, `dual_centers`, `soft_transparent`, `warm_motion`, `full`.

## Notes
- Single pass, nearest sampling only. Active path: 8 nearest reads without motion blur, 40 nearest reads with Enable Motion Blur + Shutter Angle > 0 (5 taps x 4 channels x 2 clips); Transparent mode skips out-of-frame taps. 0/100 completion skip everything.
- Clean-room approximations: scales are linear in eased phase; motion blur is a 5-tap radial smear; aspect is an area-preserving horizontal stretch per clip. Defaults/ranges are MainFX choices. Details and formulas are in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_cross_zom_dissolve --effect-preset classic_cross --effect-params '{"completion":50}' --effect-input to=shot2.png`.
