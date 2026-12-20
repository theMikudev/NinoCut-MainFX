---
name: mainfx-bcc-color-correction
description: mainfx-bcc-color-correction usage notes for the NinoCut MainFX suite.
---

# BCC Color Correction

Use `com.themikudev.mainfx.bcc_color_correction` for classic Continuum-style color correction with hue rotation, color-space-aware saturation, brightness/contrast, output levels and mix.

- Controls: `brightness` (-100..100, default 0), `contrast` (-100..100, default 0), `color_space` (`Legacy`, `HSI`, `HSL` default, `HSV`, `HSP`, `HSLuma`), `hue` (-180..180 deg, default 0), `hue_fine` (int -180..180 deg, default 0), `saturation` (-100..100, default 0), `output_black` (0..1, default 0), `output_white` (0..1, default 1), `mix_with_original` (0..100, default 0).
- `saturation` scales saturation in `color_space`: negative removes color (-100 = grayscale), positive adds it (+100 = 2x). `hue` + `hue_fine` rotate hue on the HSL wheel. `brightness` is additive value/100; `contrast` is gain `1 + value/100` around 0.5; output levels remap `output_black + clamp(c) * (output_white - output_black)`.
- Presets: `neutral`, `warm_sunset`, `cool_cinema`, `vivid_pop`, `muted_film`, `hsi_boost`, `hsp_warm_glow`, `clean_broadcast`, `bright_air`, `half_mix_vivid`.
- Example: `--effect-preset vivid_pop` or `--effect-params '{"color_space":"HSLuma","hue":10,"saturation":15,"contrast":12,"output_black":0.02}'`.
- Alpha is preserved; RGB is processed unpremultiplied and re-premultiplied. Defaults are identity; neutral or Mix 100 pixels early-out. No extra inputs, zero texture taps, zero loops; clean-room formula, not pixel-identical to Boris FX Continuum.
