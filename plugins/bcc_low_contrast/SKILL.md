---
name: mainfx-bcc-low-contrast
description: mainfx-bcc-low-contrast usage notes for the NinoCut MainFX suite.
---

# BCC+ Low Contrast

Use `com.themikudev.mainfx.bcc_low_contrast` to spread highlight light into darker areas, lower contrast and keep bright areas bright.

- `light_brightness` (0..100, default 40) sets the intensity of light spread into darker tones; `light_spread` (0..100, default 50) sets how far light reaches into shadows; `shadow_brightness` (-100..100, default 0) lifts (positive) or darkens (negative) shadow areas only.
- Matte Group: `matte_position` (0..100, default 55) is the luma threshold center, `matte_range` (default 30) the luma range/transition width, `matte_blur` (default 20) extra edge softness. Blur is modeled as tone-space softness, not a spatial blur, in this single-pass version.
- `view` selects Output, Matte (grayscale highlight matte diagnostic) or Spread (grayscale contrast-gradient diagnostic). Presets: `soft_diffusion`, `haze_lift`, `gentle_milk`, `deep_shadows`, `wide_spread`, `tight_highlights`, `half_mix`, `matte_view`, `spread_view`.
- `mix_with_original` (0..100, default 0 = full effect) blends back to the source. `gpu_rendering` is parity-only. Alpha is preserved and RGB is processed unpremultiplied. The spread model is a clean-room approximation, not pixel-identical to Continuum.
