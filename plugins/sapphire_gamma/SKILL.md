---
name: mainfx-sapphire-gamma
description: mainfx-sapphire-gamma usage notes for the NinoCut MainFX suite.
---

# Gamma

Use `com.themikudev.mainfx.sapphire_gamma` (Boris FX Sapphire 2027 Adjust -> Gamma, clean-room remake) to gamma-correct clips with independent R/G/B control, Scale Lights, Offset Darks and an optional matte mask.

## Behavior
- Per channel straight RGB: `out = clamp(pow(s, 1/G) * L + O, 0, 1)` where `G = (Gamma / From Gamma) * (Gamma_c / From Gamma_c)`, `L = Scale Lights * Scale Lights_c`, `O = Offset Darks + Offset Darks_c`.
- Gamma > 1 brightens mid-tones, Gamma < 1 darkens them, From Gamma divides Gamma (From Gamma 2.2 gives the inverse of Gamma 2.2). Alpha is unchanged; RGB is processed straight and re-premultiplied.
- Optional matte: turn on `use_matte` and pass `--effect-input matte=<image>`. `mask_use` Luma (Rec.709) or Alpha; `blur_mask` blurs the mask (sigma = blur_mask * 0.25 * min(width, height) px); `invert_mask` applies the effect where the matte is black. With `use_matte` off the effect covers the whole frame.

## Presets / starting points
- `brighten_midtones` (gamma 2), `darken_midtones` (gamma 0.5), `warm_tone`, `cool_tone`, `contrast_crush`, `faded_lift`, `linearize_2_2` (from_gamma 2.2).
- `masked_warm` needs `--effect-input matte=<image>` (inverted blurred Luma mask, warm grade).
- Animate `gamma` or `from_gamma` with ease keyframes (e.g. 1.0 -> 1.6 over 20 frames) for a fade or exposure-lift look. Keep `gamma` and `from_gamma` within 0.1..10, `scale_lights*` 0..10, `offset_darks*` -8..2, `blur_mask` 0..10.
- Example: `--effect-preset warm_tone --effect-params '{"gamma":1.2,"offset_darks":-0.03}'`.
