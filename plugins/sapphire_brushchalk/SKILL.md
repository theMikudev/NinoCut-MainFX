---
name: mainfx-sapphire-brushchalk
description: mainfx-sapphire-brushchalk usage notes for the NinoCut MainFX suite.
---

# BrushChalk

Use `com.themikudev.mainfx.sapphire_brushchalk` for chalk, pastel, pencil or sponge drawing looks built from layered brush dabs.

- `shape`: Match To Style (Sponge, default) | Felt Tip | Splat | Water Color | Stipple | Pencil | Pastel | Sponge | Splodge | Round | Cubes.
- Brush geometry: `max_size` (0..10, default 1.5; diameter = max_size * 0.02 * min(width,height) px), `size_range` (0..1, shrinks smaller layers), `angle` / `vary_angle` (degrees), `contour_alignment` (0 = Angle only, 1 = follow contours).
- Layers: `layers` (1..5), `density` (1..100), `rel_x_density` / `rel_y_density`, `vary_position` (0 = regular grid).
- Chalk look: `chalkiness` (0 smooth .. 1 coarse/grainy), `blending` (per-brush transparency), `contrast` (around mid-grey).
- Colour: `smooth_colors` (>0.0005 uses bilinear colour taps), `use_source_color` (0 Paint Color .. 1 source), `paint_color`, `bg_opacity` (0 = brushes only over alpha), `seed`.
- Optional matte: enable `use_matte` and pass `--effect-input matte=<image>` (`matte_use` Luma scales/tints source brush colours per channel, Alpha uses matte alpha; `matte_invert`). Missing matte leaves colours unscaled.
- Presets: chalk_default, soft_pastel, dry_sponge, stipple_layers, pencil_sketch, white_darkboard, cubes_collage.
- Limits: single shader; 2 shared gradient taps + 1 colour tap per layer (max 5 layers); analytic hashed dabs approximating Sapphire S_Brush:Chalk. Example: `--effect-plugin com.themikudev.mainfx.sapphire_brushchalk --effect-preset soft_pastel`.
