---
name: mainfx-bcc-silk
description: mainfx-bcc-silk usage notes for the NinoCut MainFX suite.
---

# BCC+ Silk

Use `com.themikudev.mainfx.bcc_silk` for edge-aware skin smoothing that softens wrinkles, blemishes and fine detail while keeping coarse features (eyes, nose, mouth) sharp, with an optional matte limit and a full Color Correct grade.

## Key parameters
- `view`: Output (default) or Matte (grayscale active smoothing matte; white = smoothing).
- `detail_smoothing` 0..100% (default 50): 0 = identity, 50 = 8 px tap radius, 100 = 16 px radius and full edge-aware blend.
- Color Correct Group: `hue` (-180..180), `saturation`, `brightness`, `contrast`, `gamma` (positive lightens), `temperature` (+ cooler/bluer, - warmer/redder), `cyan_magenta` (+ magenta, - cyan), `red`, `green`, `blue` (all default 0).
- Matte Group: `matte_enable` (default false), `extract_on` (Luminance default; Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow), `matte_position` 0..100% (default 50), `matte_range` 0..100% (default 50; higher = more values), `matte_blur` 0..100% (default 10), `matte_invert` (default false).
- `gpu_rendering`: documented no-op for NinoCut WASM.

## Optional input
- `matte` (role matte, not required): nearest-sampled matte image rescaled to source size; Rec.709 luminance is the smoothing mask (white = smoothing occurs) when Matte Enable is on. Position/Range/Blur apply only to the extracted-source path.

## Presets
`natural_skin`, `smooth_portrait`, `bridal_silk`, `editorial_detail`, `full_silk`, `highlight_matte`, `matte_view`.

## Notes
- Single shader pass, 5 nearest source taps (center + 4-tap cross) with luma-range edge weight, alpha preserved, RGBA8 source-sized output.
- Early-outs: identity when Detail Smoothing = 0 or the matte fully blocks smoothing (with neutral Color Correct); neighbour loop skipped when smoothing amount <= 0.0001.
- Defaults, 5-tap cross filter, luma-range weights and matte band formulas are clean-room approximations (see README.md).
