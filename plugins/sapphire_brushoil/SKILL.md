---
name: mainfx-sapphire-brushoil
description: mainfx-sapphire-brushoil usage notes for the NinoCut MainFX suite.
---

# BrushOil

Use `com.themikudev.mainfx.sapphire_brushoil` for oil-painting looks built from layered, lit brush dabs.

- `shape`: Match To Style (Round, default) | Felt Tip | Splat | Water Color | Stipple | Pencil | Pastel | Sponge | Splodge | Round | Cubes.
- Brush geometry: `max_size` (0..10, default 1.5; diameter = max_size * 0.02 * min(width,height) px), `size_range`, `angle` / `vary_angle` (deg), `contour_alignment` (0 = Angle only, 1 = follow contours).
- Layers: `layers` (1..5), `density` (1..100), `rel_x_density` / `rel_y_density`, `vary_position`.
- Paint body: `roughness` (highlight strength on paint), `intensity` (grows dab perimeter and opacity), `deterioration` (crack/peel shadows), `contrast`.
- Colour: `smooth_colors` (bilinear colour taps above 0.0005), `use_source_color`, `paint_color`, `bg_opacity` (0 = brushes only over alpha), `seed`.
- Optional matte: enable `use_matte` and pass `--effect-input matte=<image>` (`matte_use` Luma scales/tints source colours per channel, Alpha uses matte alpha; `matte_invert`).
- Presets: oil_default, thick_impasto, cracked_peel, broad_contour, pastel_comet, gold_mono_oil, cubes_mosaic.
- Limits: single shader; 2 shared gradient taps + 1 colour tap per layer; clean-room grain-based highlight/crack model instead of Sapphire's undocumented S_Brush:Oil lighting. Example: `--effect-plugin com.themikudev.mainfx.sapphire_brushoil --effect-preset thick_impasto`.
