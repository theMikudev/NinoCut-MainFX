---
name: mainfx-match-grain
description: mainfx-match-grain usage notes for the NinoCut MainFX suite.
---

# Match Grain

Use `com.themikudev.mainfx.match_grain` to copy grain character from a noise source onto the source layer. Requires `--effect-input noise_source=<image>` (pre-sized 1:1 to the layer, opaque). The shader samples 8 analysis quads over a `sample_size` (default 24 px) patch at `sample_position` and derives per-channel high-pass RMS weights and amplitude; `compensate_for_existing_noise` subtracts destination variance. Tweak with `intensity`, `size` (px), `softness` (%), `aspect_ratio`, channel intensities/sizes, `monochromatic`, `saturation`, `tint_color`/`tint_amount`, `blending_mode` (Film/Multiply/Add/Screen/Overlay), `shadows`/`midtones`/`highlights`/`midpoint`/channel balances, `animation_speed`, `animate_smoothly`, `random_seed`, `blend_with_original` (optional `matte` input with `use_matte`), `viewing_mode`. Presets: default, film_soft_color, fine_mono, heavy_grain, compensated_clean, overlay_midtones, still_seeded, smooth_slow_grain, tinted_warm, half_blend, noise_samples_view, preview_patch, corner_samples.
