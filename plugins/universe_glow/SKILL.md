---
name: mainfx-universe-glow
description: mainfx-universe-glow usage notes for the NinoCut MainFX suite.
---

# Glow

Clean-room remake of Universe — Glow (catalog `fx-rg-universe-glow`): diffused thresholded bloom with channel-driven source, anisotropic Size, additive outer/inner colors, multi-pass RGB aberration, parametric mask, deterministic noise and separate glow/source opacity.

Use `com.themikudev.mainfx.universe_glow` for soft light blooms on titles, practical lights and bright highlights.

## Key parameters
- `input_channel`: RGBA (default, premultiplied luminance), Luminance, Lightness, Red, Green, Blue, Alpha. `threshold` 0..100% and `threshold_softness` 0..100% pick highlights.
- `size` (px spread; sigma = size*0.5), `width`/`height` (anamorphic multipliers), `falloff` (higher = tighter decay), `intensity` (0..5), `gamma` (>1 brightens). Size 0 or Intensity 0 = no glow.
- Color: `color_1` outer edge, `color_2` interior, `color_strength` 0..100%; `saturation`.
- Aberration: `aberration_x/y` (px, -64..64), `red_scale`/`green_scale`/`blue_scale`, `aberration_passes` 1..8, `aberration_falloff` None|Linear|Smooth, `chromatic_saturation`, `aberration_tint`.
- Mask: `use_mask`, `mask_shape` Ellipse|Rectangle, `mask_position` (normalized), `mask_width`/`mask_height` (px), `link_width_height`, `mask_rotation`, `feather_mask` (%), `invert_mask`, `show_masked_area`.
- Output: `noise`, `glow_opacity`, `source_opacity`, `quality` Draft|Production|Extreme|Legacy.

## Presets
- `default_glow` — balanced luminous bloom.
- `green_tint` — green additive Color 1/2 tint.
- `vertical_spectrum` — tall vertical blue-to-magenta streak with smooth aberration.
- `chromatic_streaks` — wide anamorphic luminance glow with linear-pass aberration and noise.
- `masked_spotlight` — warm feathered elliptical mask glow.
- `soft_diffusion` — fast Draft-quality soft bloom.

Animate `size`, `intensity`, `threshold`, colors or `glow_opacity` with keyframes; set `source_opacity` to 0 to inspect the glow alone, or enable `show_masked_area` to preview the mask. No extra inputs are required.
