---
name: mainfx-bcc-channel-blur-dissolve
description: mainfx-bcc-channel-blur-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Channel Blur Dissolve

Use `com.themikudev.mainfx.bcc_channel_blur_dissolve` for a clean-room BCC+ Channel Blur Dissolve transition: an animated blur envelope peaks mid-transition while an underlying cross-dissolve blends the outgoing source into the incoming `to` image, with independent R/G/B/A blur radii. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out and bypass blur/dissolve/grade).
- Channel Blur Group: `blur_quality` Box | Pyramid | Pyramid Smoother | Gaussian (default Pyramid; all use the same 5-tap nearest cross, only weights differ); `blur` 0..100 px at the midpoint (default 30); `blur_x`, `blur_y` 0..2 (default 1); `blur_red`, `blur_green`, `blur_blue`, `blur_alpha` 0..2 (default 1); `edge_mode` Transparent | Repeat | Reflect (default Repeat).
- Color Correct Group (neutral defaults, active transition only): `hue` -180..180, `saturation` 0..400, `brightness` -100..100, `contrast` 0..400, `gamma` 0.1..4, `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400.
- Animation Tuning: `glow_ease_in`, `glow_ease_mid`, `glow_ease_out` 0..100% (default 0; mid raises the envelope exponent `(4u(1-u))^(1+mid)`); `dissolve_duration` 0..100% (default 100; smaller concentrates the dissolve in the middle).

## Presets
`soft_rgb`, `anamorphic`, `chromatic_split`, `transparent_gaussian`, `warm_grade`, `full`.

## Notes
- Single pass, no loops beyond a fixed 5-tap cross, nearest sampling only. Active path costs up to 5 positions x 4 channels x 2 inputs = 40 nearest reads per pixel; Transparent mode skips out-of-frame taps. 0/100 completion skip everything.
- Clean-room approximations: Blur Quality styles are weights on one 5-tap cross (no true multi-pass box/pyramid/gaussian, no diagonal taps); grade constants and envelope shape are original MainFX choices. Details and formulas are in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_channel_blur_dissolve --effect-preset soft_rgb --effect-params '{"completion":50}' --effect-input to=shot2.png`.
