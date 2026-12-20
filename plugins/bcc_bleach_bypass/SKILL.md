---
name: mainfx-bcc-bleach-bypass
description: mainfx-bcc-bleach-bypass usage notes for the NinoCut MainFX suite.
---

# BCC+ Bleach Bypass

Use `com.themikudev.mainfx.bcc_bleach_bypass` for a desaturated, high-contrast film-lab bleach-bypass look: a silver (Rec.709 luma) layer is overlaid on the color image.

## Key parameters
- `amount` 0..100% (default 100; 0 = neutral early-out): strength of the silver overlay.
- `saturation` -100..100% (default 0): -100 neutral grayscale, 0 original chroma on the base, +100 doubled chroma.
- `contrast` -100..100% (default 0): global contrast around mid-gray after the bleach blend.
- `temperature` -100..100% (default 0): positive = cooler/bluer, negative = warmer/redder.
- `mix_with_original` 0..100% (default 0): blend back to the untouched source.
- `gpu_rendering` is a documented no-op for NinoCut WASM (same deterministic RGBA8 output for all options).

## Presets
`classic_bleach`, `pastel_bypass`, `gritty_war`, `cinema_mild`, `warm_silver`, `half_mix`.

## Notes
- Single pass, no extra inputs, source-sized RGBA8 output, premultiplied alpha preserved.
- Formulas and undocumented defaults are clean-room approximations documented in README.md.
