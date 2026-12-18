---
name: mainfx-noise
description: mainfx-noise usage notes for the NinoCut MainFX suite.
---

# Noise

Use `com.themikudev.mainfx.noise` to add grain. `amount_of_noise` is 0..100% (default 10), `use_color_noise` toggles independent RGB noise vs monochrome, `clipping` clamps RGB before premultiplication. Deterministic per frame and pixel; alpha preserved. Presets: subtle_grain, heavy_color.
