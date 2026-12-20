---
name: mainfx-bcc-swish-glow
description: mainfx-bcc-swish-glow usage notes for the NinoCut MainFX suite.
---

# BCC+ Swish Glow

Use `com.themikudev.mainfx.bcc_swish_glow` for a clean-room BCC+ Swish Glow: an automatic fast swish pan between source and `to` with bounded 7-tap motion blur and a soft two-radius film glow across the active transition. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both bypass pan/blur/glow).
- Main: `invert_wipe`; `pan_direction` Right to Left/Left to Right/Top to Bottom/Bottom to Top; `roll_speed` 0..200%; `separation` 0..200%; `motion_blur` 0..100%; `use_colored_background`; `background_color` #000000.
- Film Glow: `glow_intensity` 0..200% (default 60); `glow_color` #ffffff; `glow_radius` 0..100%; `glow_desaturation` 0..100%; `glow_threshold` 0..100%; `glow_from_alpha`; `glow_boost_alpha` 0..100%; `glow_under_source` 0..100%.
- Secondary Glow: `secondary_enable`; `secondary_intensity` 0..200%; `secondary_color`; `secondary_radius` 0..100%; `secondary_threshold` 0..100%.
- Extras: `glow_apply_mode` Screen/Add. Animation Tuning: `ease_in`, `ease_mid`, `ease_out` 0..100%.

## Presets
`classic_swish`, `fast_white_flash`, `vertical_gap`, `inverted_soft`, `flash_add_wide`.

## Notes
- Seven stages (`pan`, `glow_src`, `blur1_h/v`, `blur2_h/v`, final shader), nearest sampling only. Bounded cost: up to 7 pan clip taps, four 9-tap pass-buffer blurs, 1 + 3 pass reads; no radius-dependent loops. Glow floor `0.45+0.55*env` keeps glow present on every active frame.
- Clean-room approximations: swish is two tiled clips with a configurable gap (not a 3D camera); secondary glow is a wide two-stage blur; RGB independent glows, radius X/Y, threshold colour, extra apply modes, edge handling and color-correct are not modelled. Defaults/ranges are MainFX choices. See README.md.
- Fuel: host budget `min(2,000,000,000,200,000,000 + width*height*1024)`; exact 0/100 completion returns source/`to` and zeroes glow immediately.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_glow --effect-preset classic_swish --effect-params '{"completion":50}' --effect-input to=shot2.png`.
