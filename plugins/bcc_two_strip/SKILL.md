---
name: mainfx-bcc-two-strip
description: mainfx-bcc-two-strip usage notes for the NinoCut MainFX suite.
---

# BCC+ Two Strip

Use `com.themikudev.mainfx.bcc_two_strip` for a Technicolor two-strip look: strong reds and greens, creamy yellows and muted slate blues (no strong blue record).

## Key parameters
- `view`: `Output` (full composite), or `Red` / `Green` / `Blue` (grayscale diagnostic of that graded strip channel; bypasses Opacity and Mix).
- `opacity` 0..100% (default 100; 0 = source early-out): intensity of the strip effect.
- `red_intensity`, `green_intensity`, `blue_intensity` 0..100 (default 55): strip exposure gains, 50 = 1.0, 100 = 1.80, 0 = 0.55. Blue Intensity acts on the synthesized blue record.
- `red_smooth`, `green_smooth`, `blue_smooth` 0..100% (default 10): 3-tap separable Gaussian blur of each isolation matte (0.5..12.5 px reach); 0 uses the raw matte.
- Color Correct: `hue` -180..180, `saturation` / `brightness` / `contrast` / `gamma` / `temperature` / `cyan_magenta` / `red` / `green` / `blue` -100..100, `mix_with_original` 0..100 (100 = source early-out).
- `gpu_rendering` is a parity-only no-op.

## Presets
`two_strip_classic`, `golden_age`, `crimson_velvet`, `olive_grove`, `faded_tapestry`, `cool_twilight`.

## Notes
- 3 intermediate passes (matte, per-channel horizontal blur, per-channel vertical blur) + final shader; no extra inputs; RGBA8, same dimensions; premultiplied alpha preserved.
- Isolation: R/G strips use (channel - 0.14 * max(other primary channels)) / 0.86; the synthesized blue record is 0.32*R_iso + 0.28*G_iso + 0.40*sourceBlue, which limits blues and warms reds/skin while keeping white neutral.
- Clean-room formulas, defaults and omitted host features are documented in README.md.
