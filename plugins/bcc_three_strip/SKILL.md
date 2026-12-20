---
name: mainfx-bcc-three-strip
description: mainfx-bcc-three-strip usage notes for the NinoCut MainFX suite.
---

# BCC+ Three Strip

Use `com.themikudev.mainfx.bcc_three_strip` for a vivid Technicolor three-strip look with rich, clean primaries and bright secondary colors.

## Key parameters
- `view`: `Output` (full composite), or `Red` / `Green` / `Blue` (grayscale diagnostic of that graded strip channel; bypasses Opacity and Mix).
- `opacity` 0..100% (default 100; 0 = source early-out): intensity of the strip effect.
- `red_intensity`, `green_intensity`, `blue_intensity` 0..100 (default 55): strip exposure gains, 50 = 1.0, 100 = 1.80, 0 = 0.55.
- `red_smooth`, `green_smooth`, `blue_smooth` 0..100% (default 10): 3-tap separable Gaussian blur of each isolation matte (0.5..12.5 px reach); 0 uses the raw matte.
- Color Correct: `hue` -180..180, `saturation` / `brightness` / `contrast` / `gamma` / `temperature` / `cyan_magenta` / `red` / `green` / `blue` -100..100, `mix_with_original` 0..100 (100 = source early-out).
- `gpu_rendering` is a parity-only no-op.

## Presets
`technicolor_classic`, `vivid_musical`, `emerald_isle`, `warm_amber`, `soft_pastel_strips`, `cool_sapphire`.

## Notes
- 3 intermediate passes (matte, per-channel horizontal blur, per-channel vertical blur) + final shader; no extra inputs; RGBA8, same dimensions; premultiplied alpha preserved.
- Isolation: each strip = (channel - 0.18 * max(other two)) / 0.82. White/gray stay neutral; primaries are pushed toward pure, saturated colors.
- Clean-room formulas, defaults and omitted host features are documented in README.md.
