---
name: mainfx-directional-blur
description: mainfx-directional-blur usage notes for the NinoCut MainFX suite.
---

# Directional Blur

Use `com.themikudev.mainfx.directional_blur` for motion-like blur along one angle: `direction` in degrees, `blur_length` 0..100 px. Presets: soft_10, vertical_25.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1080x1080 = 1,394,393,600; 1920x1080 = 2,000,000,000). Zero-sample passthroughs now pass full-frame HD.
- **Verified failures with SDK/CLI 1.8.0:** default `directional_blur` and `vertical_25` at 1080x1080 exhaust the 1.394B budget; a nearest-filter-only variant (2 taps x 4 channels) also exhausted 1.394B (MainFX issue #4, upstream NinoCut issue #20).
- **blur_length: 0** is a zero-sample early-out passthrough; it now passes full-frame 1920x1080 under 1.8.0.
- Non-zero tap count adapts to layer area: <=5,000 px uses up to 17 samples; >5,000 px caps at 5; >20,000 px caps at 3; >50,000 px caps at 2 samples per pixel.
- SDK 1.7.0 verified maximum square layer at `blur_length: 22`: **224x224 ok; 256x256 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; larger regions (e.g. ~880x180 + padding / ~1060x360) still exceed the budget — use a smaller padded region or NinoCut's built-in blur for full-frame motion.
- Output format `rgba8`, dimensions same; premultiplied RGBA is averaged together.
