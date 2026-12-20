---
name: mainfx-bcc-high-contrast
description: mainfx-bcc-high-contrast usage notes for the NinoCut MainFX suite.
---

# BCC+ High Contrast

Use `com.themikudev.mainfx.bcc_high_contrast` to produce a strong, extreme high-contrast image with minimal controls.

- `contrast` (0..100, default 50) drives the contrast shaping: 0 is neutral, 50 is a strong S-curve (2.5x linear gain + 37.5% smoothstep blend), 100 is extreme (4x gain + full smoothstep blend).
- `amount` (0..100, default 100) blends the original (0) to the filtered version (100).
- `mix_with_original` (0..100, default 0) blends the result back toward the original; 100 = original. Presets: `punchy`, `extreme`, `maximum`, `subtle_pop`, `half_amount`, `half_mix`, `faded_back`.
- Neutral early-out when Contrast = 0, Amount = 0 or Mix = 100. `gpu_rendering` is parity-only. Alpha is preserved and RGB is processed unpremultiplied. The transfer curve is a clean-room approximation, not pixel-identical to Continuum.
