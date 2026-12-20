---
name: mainfx-bcc-glow
description: mainfx-bcc-glow usage notes for the NinoCut MainFX suite.
---

# BCC+ Glow

Use `com.themikudev.mainfx.bcc_glow` for clean-room BCC+ Glow bloom: thresholded emission is blurred with an anisotropic Gaussian and blended Add or Screen over the source.

- Core look: `matte_position` / `matte_range` pick the luminance range that glows (default 50 ± 20%); `blur_x`, `blur_y` set softness (sigma = value/2 px); `blur_gang` = true forces Blur Y to follow Blur X (disable for anamorphic streaks).
- Strength and tint: `glow_brightness` (0..400%), `glow_color`, `blend` = Screen (default) or Add; presets `soft_bloom`, `dream_glow`, `neon_cyan`, `hot_add`, `anamorphic_streak`.
- Color Correct Group (`hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue`) grades the glow only: gamma positive lightens, temperature positive cools (bluer), cyan_magenta positive goes magenta.
- `glow_from_alpha` (0..1) switches the glow source from RGB color to grayscale source alpha (`alpha_matte_glow` preset); `glow_under_source` (0..1) moves glow behind the source and lets it spill into transparent areas.
- `view` = Matte (`matte_view` preset) displays the blurred glow matte; `mix_with_original` (0..100, default 0 = full effect) blends back the original; `gpu_rendering` is parity-only.
- Alpha is preserved at `glow_under_source` = 0 and grows with under-source glow. Blur, matte and color formulas are clean-room approximations, not pixel-identical to Continuum.
