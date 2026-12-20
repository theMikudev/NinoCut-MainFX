---
name: mainfx-bcc-lens-flare
description: mainfx-bcc-lens-flare usage notes for the NinoCut MainFX suite.
---

# BCC Lens Flare

Use `com.themikudev.mainfx.bcc_lens_flare` for photographic lens flares: hot spot, anamorphic streak, star spikes, rainbow chroma ring and a chain of aperture ghosts along a Position-to-Pivot axis.

Key controls:
- Flare Group: `position` (default [0.72, 0.30]), `pivot` (default [0.5, 0.5]), `blend` Screen/Add, `color`, `brightness`, `scale`, `aspect`, `angle`, `softness`, `mix_with_original`.
- Flare Elements: `hot_spot_size`, `hot_spot_brightness`, `streak_brightness`, `streak_length`, `spikes_count` 0..12, `spikes_brightness`, `spikes_length`, `chroma_ring_brightness`, `chroma`.
- Ghosts: `ghosts_count` 0..8, `ghosts_brightness`, `ghost_spacing`.
- Flicker/Noise: `flicker_amount`, `flicker_speed`, `noise_amount`, `noise_scale`.

Presets: `warm_anamorphic`, `six_point_star`, `cool_ghost_chain`, `prism_ring`, `sparkling_noise`, `subtle_glint`.

Tips:
- Place `position` on a real practical light or bright highlight; move `pivot` to change where the ghost chain crosses the frame.
- For horizontal anamorphic streaks raise `aspect` to 1.8-2.5, `streak_brightness` and `streak_length`, and lower `spikes_brightness`.
- Chroma 0-40 gives subtle rainbow fringing; 80-100 gives prismatic rings and ghosts.
- Animate `angle` slowly for rotating star glints, `brightness` for breathing, or `flicker_amount`/`flicker_speed` for organic shimmer.
- Add is punchier; Screen preserves highlight detail. Set `brightness` or `mix_with_original` to 0 for neutral output.
