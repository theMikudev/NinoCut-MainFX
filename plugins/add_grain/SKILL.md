---
name: mainfx-add-grain
description: mainfx-add-grain usage notes for the NinoCut MainFX suite.
---

# Add Grain

Use `com.themikudev.mainfx.add_grain` to add synthetic film grain. `preset` (Default, Film 8mm, Film 16mm, Film 35mm) sets base size/amount/softness/saturation; `intensity`, `size`, `softness` are multipliers relative to it (1.0 = unchanged). `blending_mode` is Film/Multiply/Add/Screen/Overlay; `shadows`/`midtones`/`highlights` (percent, 100 = full) with `midpoint` and channel balances weight grain by tone; `monochromatic`, `tint_amount`, `tint_color`, `saturation` control color; `animation_speed`, `animate_smoothly`, `random_seed` (0..99) animate grain; `blend_with_original` (0..100) mixes back to source (optional `matte` input with `use_matte`); `viewing_mode` Final Output/Preview/Blending Matte/Noise Samples. Presets: default, film_8mm, film_16mm, film_35mm, fine_mono_35mm, heavy_color, midtones_only, soft_screen_motion, still_seed_overlay, half_blend_original, tinted_sepia, preview_region, noise_samples_view.
