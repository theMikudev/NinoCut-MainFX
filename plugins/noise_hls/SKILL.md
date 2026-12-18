---
name: mainfx-noise-hls
description: mainfx-noise-hls usage notes for the NinoCut MainFX suite.
---

# Noise HLS

Use `com.themikudev.mainfx.noise_hls` to add grain to hue, lightness and saturation independently. `noise` is Uniform, Squared (high contrast) or Grain (smooth film grain sized by `grain_size` 0.5..64 px); `hue`, `lightness`, `saturation` are 0..100% noise weights; `noise_phase` (-100..100 revolutions) is the only animation driver (no auto animation; keyframe it). Alpha is preserved. Presets: uniform_lightness, squared_contrast, film_grain, coarse_grain, hue_chroma, phase_shifted.
