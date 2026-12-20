---
name: mainfx-bcc-caustics
description: mainfx-bcc-caustics usage notes for the NinoCut MainFX suite.
---

# BCC Caustics

Use `com.themikudev.mainfx.bcc_caustics` to generate animated water caustics/plasma light patterns and composite them over footage.

Key controls:
- `view`: "Final Output" (default), "Wave Source" (grayscale height diagnostic) or "Color Source" (caustic light layer over black). Diagnostics are premultiplied by source alpha.
- `compositing`: Normal, Add, Screen (default), Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference, None (Screen over solid `color` background).
- Wave generator: `wave_source` = Fractals (default), Filtered Layer or Aux Layer; `wave_area_scale` 0.1..5, `wave_height` 0..10, `projection_distance` 0.1..5, `wave_smoothing` 0..100, `sampling_density` 0..100, `wispiness` 0..100.
- Fractal group: `fractal_frequency` 0.1..10, `fractal_detail` 1..8 octaves, `x_position`/`y_position` 0..1, `mutation_rate` 0..20 cycles/s (uses timeline `time`), `random_seed` 0..10000.
- Color/alpha: `color`, `color_source` (Color Control / Filtered Layer / Aux Layer), `alpha_source` (Unmult Image / Opaque / Filtered Layer / Aux Layer), `brightness` -100..100, `contrast` 0..400, `softness` 0..100, `mix_with_original` 0..100.
- Optional input `aux_layer` (`--effect-input aux_layer=<image>`) supplies Aux Layer wave maps, caustic tints or alpha. If absent, Aux wave falls back to Fractals and Aux color/alpha to Color control/source alpha. With Filtered/Aux wave source, `wave_channel` selects Luminance, Brightness, Alpha, Red, Green or Blue.
- Presets: `pool_floor`, `fine_ripples`, `deep_pool`, `plasma_add`, `pure_caustics_map`, `aux_wave_refraction`, `wave_source_preview`, `color_source_preview`.
- Tips: use `wave_source_preview` then tune frequency/detail/area before going back to Final Output. Use `pure_caustics_map` (Normal, white) for a grayscale light matte. Animate `mutation_rate` or `wave_height` with keyframes; frame-driven evolution is deterministic.
- Clean-room note: 3 passes (wave height → curvature focusing → composite), octaves capped 1..8; Mix with Original 100% in Final Output skips fractal generation and returns the source. Formula, defaults and approximations (focusing estimate, aux fallbacks, None mode) are documented in README.md.
