---
name: mainfx-directional-blur
description: mainfx-directional-blur usage notes for the NinoCut MainFX suite.
---

# Directional Blur

Use `com.themikudev.mainfx.directional_blur` for motion-like blur along one angle: `direction` in degrees, `blur_length` 0..100 px. Presets: soft_10, vertical_25.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0)
- Host limit: **200,000,000 WASM fuel per image effect call**, fixed per call. A zero-sample passthrough fails above ~500k pixels (`invert` passes 800x450, fails 960x540), so full-frame 1920x1080/1080x1080 cannot run for any plugin (NinoCut issue #11, fuel scaling).
- **blur_length: 0** is a zero-sample early-out passthrough (verified 800x450 ok; fails at 960x540+ due host fuel only).
- Non-zero tap count adapts to layer area: <=5,000 px uses up to 17 samples; >5,000 px caps at 5; >20,000 px caps at 3; >50,000 px caps at 2 samples per pixel.
- Verified maximum square layer at `blur_length: 22`: **224x224 ok; 256x256 fails** at 200M fuel. Region examples from issue #4 (~880x180 with padding, ~1060x360) exceed the budget; use a smaller padded region, reduce tapping outside the plugin, or use NinoCut built-in blur for full-frame motion.
- Output format `rgba8`, dimensions same; premultiplied RGBA is averaged together.
