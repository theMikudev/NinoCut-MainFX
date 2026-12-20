---
name: mainfx-bcc-spin-blur-dissolve
description: mainfx-bcc-spin-blur-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Spin Blur Dissolve

Use `com.themikudev.mainfx.bcc_spin_blur_dissolve` for a clean-room BCC+ Spin Blur Dissolve: an automatic clockwise/counterclockwise spin with a bounded 7-tap rotational blur, center travel, zoom spiral and 3-tap prism colour split over a dissolve. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, prism bypassed at both).
- Center Point: `center_animation` Center/Start -> End; `center` [0.5,0.5], `center_start` [0.35,0.5], `center_end` [0.65,0.5]; `center_ease` 0..100%.
- Spin Blur: `angle_delta` -720..720 deg (default 180); `zoom_delta` 0..2 (default 0.25); `blur_amount` 0..100% (default 55); `reverse_blur_direction`, `bi_directional_blur`, `lock_start_rotation`, `reverse_zoom_spiral` bools; `prism_weight` 0..100% (default 25); `edge_mode` Repeat/Mirror/Clamp.
- Prism Colors: `short_color` #0000ff, `mid_color` #00ff00, `long_color` #ff0000.
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out`, `dissolve_duration` 0..100%.

## Presets
`classic_clockwise`, `counter_ghost`, `bi_directional`, `spiral_out`, `prism_burst`.

## Notes
- Two passes (`spin_blur` rgba32f + final shader), nearest sampling only. Active cost: up to 7 rotational taps per pixel on source and `to`, plus 3 prism pass taps when active. No sample-count or radius loops.
- Clean-room approximations: fixed 7-tap triangular blur arc (not arbitrary Sample Count); Lock Start Rotation scales rotation by the blur envelope; Reverse Zoom Spiral inverts zoom sign; Transparent edge mode is not offered; Color Correct/OSC controls are not modelled. Defaults/ranges are MainFX choices. See README.md.
- Fuel: host budget `min(2,000,000,000,200,000,000 + width*height*1024)`; exact 0/100 completion returns source/`to` immediately.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_spin_blur_dissolve --effect-preset counter_ghost --effect-params '{"completion":50}' --effect-input to=shot2.png`.
