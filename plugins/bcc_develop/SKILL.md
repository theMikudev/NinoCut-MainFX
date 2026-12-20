---
name: mainfx-bcc-develop
description: mainfx-bcc-develop usage notes for the NinoCut MainFX suite.
---

# BCC+ Develop

Use `com.themikudev.mainfx.bcc_develop` for global photo-develop tonal and color grading.

- White balance: `temperature` (-100..100, default 0; positive cooler/bluer, negative warmer/redder) and `tint` (-100..100, default 0; positive magenta, negative green).
- Tone: `exposure` (-5..5 stops, default 0), `recovery` (0..100, default 0; highlight rolloff above linear 0.5), `fill_light` (0..100, default 0; lifts linear shadows below 0.35, black stays 0), `blacks` (0..100, default 0; black point 0.95*value/100), `brightness` (-100..100, default 0; midtone-weighted additive shift), `contrast` (-100..100, default 0; gain 2^(value/100) around 0.5).
- Color: `vibrance` (-100..100, default 0; low-saturation colors respond more, orange skin hues partially protected) and `saturation` (-100..100, default 0; -100 grayscale, +100 double chroma).
- `mix_with_original` (0..100, default 0 = full effect, 100 = original). `gpu_rendering` (Default, 16 Bit Float, 32 Bit Float, Disabled) is compatibility-only.
- Presets: `neutral`, `natural_light`, `golden_hour`, `cool_cinema`, `lifted_shadows`, `punchy_portrait`, `faded_film`, `recover_highlights`, `vibrant_landscape`, `night_boost`.
- Example: `--effect-preset golden_hour` or `--effect-params '{"exposure":0.3,"recovery":25,"fill_light":20,"contrast":10,"vibrance":18}'`.
- Alpha is preserved; RGB is processed unpremultiplied and re-premultiplied. Defaults are identity; neutral or Mix 100 early-outs. No extra inputs, zero texture taps, zero loops; pipeline is a documented clean-room approximation, not pixel-identical to Continuum.
