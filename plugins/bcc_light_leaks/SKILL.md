---
name: mainfx-bcc-light-leaks
description: mainfx-bcc-light-leaks usage notes for the NinoCut MainFX suite.
---

# BCC Light Leaks

Use `com.themikudev.mainfx.bcc_light_leaks` for procedural film light leaks, camera-gap burns, edge bleeds, flash transitions and vintage overlay looks. Everything is generated procedurally; no image assets are needed.

Key controls:
- Geometry Group: `position`, `rotation`, `scale_master`, `scale_x`, `scale_y` transform the combined leak map.
- Stylize Group: `opacity`, `exposure`, `hue`, `saturation`, `blur_master`, `glow_intensity`, `glow_radius`, `glow_threshold`, `flicker_amount`, `flicker_speed`, `flicker_randomness`, `texture_mutation_rate`, `random_seed`, `use_source_alpha`, `blend_mode` (Screen/Add/Normal/Lighten/Overlay/Soft Light), `blend_mix`, `mix_with_original`.
- Generator Groups: `gen1_enable`..`gen4_enable`, `gen1_shape`..`gen4_shape` (None/Ellipse/Parabola), `gen1_opacity`..`gen4_opacity`, `gen1_threshold`..`gen4_threshold`, `start_color`, `mid_color`, `end_color`, `mid_color_position`, `generator_scale`, `generator_rotation`, `texture_amplitude`, `texture_offset`, `texture_frequency`, `texture_aspect`, `texture_detail`.

Presets: `warm_film_burn`, `cool_edge_leak`, `double_generator_gold`, `quick_flicker_flash`, `subtle_vignette_bleed`, `overlay_vintage`.

Tips:
- Screen and Add are best for luminous leaks; Overlay/Soft Light give vintage bleached looks; lower `blend_mix` toward 0 for pure Normal paint.
- Use `use_source_alpha` on transparent titles when you want the leak to paint inside existing pixels only; turn it off to let leaks extend alpha into empty areas.
- Animate `texture_mutation_rate` or `flicker_amount` for living leaks; animate `exposure` for fade-ins; animate `position`/`rotation` for sweeping leaks.
- To reduce cost, enable only the generators you need and leave `glow_intensity` at 0 if no soft halo is wanted.
