---
name: mainfx-bcc-directional-blur-dissolve
description: mainfx-bcc-directional-blur-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Directional Blur Dissolve

Use `com.themikudev.mainfx.bcc_directional_blur_dissolve` for a clean-room BCC+ Directional Blur Dissolve transition: an animated directional blur line (Box / Pyramid / Pyramid Smoother / Gaussian tap weights) peaks mid-transition while an underlying cross-dissolve blends the outgoing source into the incoming `to` image. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out and bypass blur/dissolve/grade).
- Directional Blur Group: `direction` -360..360 deg clockwise from +X (default 0 = horizontal; 90 = vertical); `blur_quality` Box | Pyramid | Pyramid Smoother | Gaussian (default Pyramid); `blur` 0..100 px peak line length (default 30); `blur_x`, `blur_y` 0..2 axis multipliers (default 1); `blur_red`, `blur_green`, `blur_blue`, `blur_alpha` 0..2 per-channel multipliers (default 1); `edge_mode` Transparent | Repeat | Reflect (default Repeat); `premultiply` bool (default true, parity no-op because NinoCut inputs are premultiplied).
- Color Correct Group (neutral defaults, active transition only): `hue` -180..180, `saturation` 0..400, `brightness` -100..100, `contrast` 0..400, `gamma` 0.1..4, `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400.
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out` 0..100% (default 0; mid raises the envelope exponent `(4u(1-u))^(1+mid)`); `dissolve_duration` 0..100% (default 100; smaller concentrates the dissolve in the middle).

## Presets
`horizontal_pan`, `vertical_pan`, `diagonal_anamorphic`, `channel_split`, `transparent_edges`, `warm_grade`, `full`.

## Notes
- Single pass, nearest sampling only. Active path costs up to 5 taps x 4 channels x 2 inputs = 40 nearest reads per pixel; with zero total extent it falls back to one mixed nearest sample (8 reads); Transparent mode skips out-of-frame taps. 0/100 completion skip everything.
- Clean-room approximations: compact 5-tap line (no true multi-pass box/pyramid/gaussian); large radii show discrete taps. Grade constants, envelope and limits are original MainFX choices. Details and formulas are in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_directional_blur_dissolve --effect-preset horizontal_pan --effect-params '{"completion":50}' --effect-input to=shot2.png`.
