---
name: mainfx-hue-saturation
description: mainfx-hue-saturation usage notes for the NinoCut MainFX suite.
---

# Hue/Saturation

Use `com.themikudev.mainfx.hue_saturation` for HSL grading. Master: `master_hue` (-180..180), `master_saturation`, `master_lightness` (-100..100). Per-range groups `reds_`, `yellows_`, `greens_`, `cyans_`, `blues_`, `magentas_` each with `_hue`, `_saturation`, `_lightness`; fixed 30-degree range + 30-degree falloff. `colorize` uses `colorize_hue` (0..360), `colorize_saturation` (0..100), `colorize_lightness` (-100..100). Presets: grayscale, sepia_tint, vivid_reds.
