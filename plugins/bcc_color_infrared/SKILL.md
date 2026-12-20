---
name: mainfx-bcc-color-infrared
description: mainfx-bcc-color-infrared usage notes for the NinoCut MainFX suite.
---

# BCC Color Infrared

Use `com.themikudev.mainfx.bcc_color_infrared` for a black-and-white infrared film look with glowing highlights (Continuum BCC+ Color Infrared, BCC Art Looks).

## Key parameters
- `view` Output | Matte (default Output); `black_and_white` Normal | Red | Green | Blue | Yellow | Orange (default Normal; photographic filter weights).
- Mist Group: `mist_blend` Add | Screen (default Screen), `mist_brightness` 0..100 (default 50 = 1x glow gain), `blur` 0..100 px (default 12; separable 5-tap binomial, spacing blur/2; also blurs the matte; 0 = early-out).
- Color Correct Group: `brightness`, `contrast`, `gamma` each -100..100 (default 0; gamma exponent 2^(-gamma/100), positive lightens).
- Matte Group: `position` 0..1 (default 0.5), `range` 0..1 (default 1 = full matte), `mix_with_original` 0..100 (default 0).
- Output rgba8, source dimensions, grayscale RGB premultiplied by preserved source alpha.

## Presets
`infrared_classic`, `red_filter`, `orange_add_glow`, `blue_filter_mist`, `matte_highlights`, `crisp_green_infrared`, `banded_glow`.

## Notes
- Four passes: prep (B&W filter + highlight + matte), horizontal 5-tap blur, vertical 5-tap blur, final shader; 15 pass fetches per active blur pass, zero texture taps elsewhere.
- Clean-room approximations: highlight threshold 0.5, matte band soft half-width 0.08, B&W weights, and shared glow/matte blur passes are documented in README.md. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
