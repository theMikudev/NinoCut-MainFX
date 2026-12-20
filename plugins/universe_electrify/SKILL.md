---
name: mainfx-universe-electrify
description: mainfx-universe-electrify usage notes for the NinoCut MainFX suite.
---

# Electrify

Clean-room remake of Universe Electrify (`com.themikudev.mainfx.universe_electrify`, catalog `fx-rg-universe-electrify`): animated grungy electric currents over footage/text. Output `rgba8`, same dimensions, premultiplied.

## Controls and defaults

- **Source and Distortion**: `noise_source` = Fractal Noise (default), Image Contours, Noise + Image Contours, Alpha Outline; `color_1` (#5ce1ff), `color_2` (#8a5cff); `distortion` 0..100% (20; 0 smooth, 100 chaotic).
- **Distortion Settings**: `distortion_scale` 0..100% (5; low = fine jaggedness, high = large smooth wobble); `distortion_influence` 0..100% (50); `distortion_octaves` int 1..8 (4).
- **Brightness & Evolution**: `brightness` 0..100% (100; 0 = invisible); `evolution_speed` 0..100 (20); `evolution_offset` -100..100 (0).
- **Blending**: `blend_mode` = None (default), Normal, Screen, Add, Multiply, Overlay, Saturation, Cutout. Docs conflict (None vs Screen); None is chosen here.
- **Fractal Noise Settings**: `fn_contrast` 1..500% (100; 40 ≈ top 8% of field, 400 ≈ top 80%); `fn_scale` 0..100% (35; low = large smooth, high = fine static); `fn_aspect` 0.05..10 (1; <1 vertical bolts, >7 horizontal ripples); `fn_rotation` -180..180 deg; `fn_scroll_x`/`fn_scroll_y` -100..100.
- **Matte Settings**: `matte_source` = None (default), Fractal Noise, Image Contours; `matte_evolution_speed` 0..100 (10); `matte_brightness` 0..100% (25); `matte_contrast` 1..500% (100); `matte_scale` 0..100% (35); `matte_aspect` 0.05..10 (1); `matte_rotation`; `matte_scroll_x`/`matte_scroll_y`; `view_matte_source` (false).
- **Mask Settings**: `enable_mask` (false), `mask_shape` Rectangle/Ellipse (Ellipse), `mask_position` [0.5,0.5], `mask_width` 600 px, `mask_height` 400 px, `mask_angle` 0, `mask_invert` (false), `mask_feather` -100..100% (0; positive = gradient outward, negative = inward toward center), `view_mask` (false).
- **Remaining**: `glow_intensity` 0..100% (25; fractal-noise sources only), `glow_radius` 1..100 px (25), `random_seed` 0..100 (1), `unmult` (false), `matte_source_alpha` (false), `electrify_opacity` 0..100% (100), `source_opacity` 0..100% (100).

## Presets

- `electric_fractal_default`, `lightning_bolts`, `plasma_currents`, `aqua_purple_swap`, `grunge_cutout`, `contour_arcs`, `masked_halo`, `matte_ripples`.

## Tips

- Animate `evolution_offset` or `evolution_speed` to move the currents; `fn_scroll_x/y` drift the noise field.
- For text/alpha layers use `noise_source` = Alpha Outline and `blend_mode` = Screen or Normal with `unmult` on black sources. `Image Contours` follows luma edges in opaque footage.
- `view_mask` / `view_matte_source` render opaque grayscale diagnostics (View Mask wins when both set); set `blend_mode` = Normal to inspect.
- Clean-room: thresholded fbm/contour field with 2-fbm domain warp; halo is 4 single-octave probes (fractal modes only); main field 4 octaves, matte 3 octaves, distortion octaves honored 1..8.
- Fuel: default = 3 fbm2 calls (4 oct + 4 oct + 4 oct) + 4 noise2 halo; contours read 8 neighbors instead; matte adds 1 fbm2 (3 oct).
