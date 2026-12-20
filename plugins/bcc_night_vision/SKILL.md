---
name: mainfx-bcc-night-vision
description: mainfx-bcc-night-vision usage notes for the NinoCut MainFX suite.
---

# BCC Night Vision

Use `com.themikudev.mainfx.bcc_night_vision` for a green, glowing, grainy night-vision lens look (Continuum BCC+ Night Vision, BCC Art Looks). Six stages: prep, glow blur H/V, matte blur H/V, final shader.

## Key parameters
- `view` Output | Matte (default Output); `black_and_white` Normal | Red | Green | Blue | Yellow | Orange (default Normal).
- Tint Group: `tint_color` (default #38ff6e), `tint_opacity` 0..100 (default 80; 0 = grayscale, 100 = full multiply tint).
- Glow Group: `glow_blend` Add | Screen (default Screen), `glow_brightness` 0..100 (default 55; gain value/50), `glow_blur` 0..100 px (default 12; 5-tap separable, 0 = copy).
- Grain Group: `grain_size` 1..16 px (default 2), `grain_amount` 0..100 (default 35; up to +/-0.5 mono; 0 = early-out), `grain_softness` 0..100 (default 30; sharp hash cells -> smooth value noise).
- Color Correct Group: `brightness`, `gamma` -100..100 (default 0), `contrast` -100..100 (default 10); gamma exponent 2^(-value/100), positive lightens.
- Matte Group: `position` 0..1 (default 0.5), `range` 0..1 (default 1), `matte_blur` 0..100 px (default 12; separate 5-tap separable matte blur), `mix_with_original` 0..100 % (default 0).
- Output grayscale/tinted RGB premultiplied by preserved source alpha; rgba8, source dimensions.

## Presets
`classic_nv`, `sharp_recon`, `soft_phosphor`, `high_gain`, `amber_ops`, `matte_view`.

## Notes
- No extra inputs, loops, buffers or state. Glow blur fetches only highlight G; matte blur fetches only matte B; shader adds 3 pass fetches and up to hash3+noise2 for grain.
- Clean-room approximations: grain is procedural (sharp cell hash blended with smooth value noise, frame-varying), glow is tinted with the tint color, original mono is the matte-gate base. Documented with fuel notes in README.md. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
