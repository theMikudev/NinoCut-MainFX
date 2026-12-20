---
name: mainfx-universe-array-gun
description: mainfx-universe-array-gun usage notes for the NinoCut MainFX suite.
---

# Array Gun

Clean-room remake of Universe Array Gun (`com.themikudev.mainfx.universe_array_gun`, catalog `fx-rg-universe-array-gun`): procedural geometric motion-graphics backgrounds from a built-in shape array, cell grid, connecting line grid, effector, animation and single overlay shape.

## Controls and defaults (grouped)

- **Array**: `grid_position` [0.5,0.5], `array_width` 1500 px, `array_height` 900 px, `columns` 12, `rows` 9.
- **Line Grid**: `draw_grid` on, `grid_style` Grid/Lines, `grid_color` #44ff99, `grid_stroke_width` 2, `grid_subdivide` off, `grid_subdivide_x/y` 2, `grid_sub_color` #2a9955, `grid_sub_stroke_width` 1, `grid_scale_x/y` 100%, `grid_angle` 0, `grid_opacity` 100%.
- **Shape Grid**: `draw_shape_grid` on, `color_a` #ff3366, `color_b` #33ccff, `color_scheme` Color A/B (Color A, Color A/B, Random A to B, Monotone, Analogous, Triadic, Complementary, Split Complementary, Square, Individual Colors), `stroke_uses_color_scheme` on, `hue_offset` 0, `lightness_1/2` 35/85, `shape_scale` 100%, `shape_rotate` 0, `shape_aspect` 1, `shape_position_random` 0, `shape_scale_random` 0, `shape_rotation_random` 0, `stagger` off, `shape_count` 85%, `shape_type_1..4` Rectangle/Circle/Triangle/Star, `shape_fill_color_1..4` #ff3366/#33ccff/#ffcc33/#66ff99, `shape_fill` on, `shape_stroke` off, `shape_stroke_color` #ffffff, `shape_stroke_width` 2, `shape_opacity` 100%, `shape_opacity_random` 0.
- **Effector**: `effector_enable` off, `effector_center` [0.5,0.5], `effector_width/height` 30%, `effector_min/max` -100/100, `effect_size` on 50%, `effect_rotation` on 90 deg, `effect_position_x/y` off 30% cell, `effect_opacity` off 30%.
- **Animation**: `animation_behavior` None (None/Random/Oscillate/Wiggle), `animation_grouping` Rows (All/Rows/Columns/Checker/Random), `animation_speed` 1, `animate_size` off 30%, `animate_rotation` off 45 deg, `animate_position_x/y` off 20% cell, `animate_opacity` off 20%.
- **Cell Grid**: `draw_cell_grid` off, `cell_shape` Circle, `cell_count` 100%, `cell_offset` [0,0], `match_grid_size` on, `cell_size` 80 px, `cell_aspect` 1, `cell_rotation` 0, `cell_rotation_random` 0, `cell_use_shape_colors` off, `cell_fill_color` #223355, `cell_opacity` 60%, `cell_opacity_random` 0, `cell_scale_random` 0.
- **Single Shape**: `draw_single_shape` off, `single_shape_type` Star, `single_position` [0.5,0.5], `single_size` 35%, `single_rotate` 0, `single_aspect` 1, `single_opacity` 100%, `single_fill` on #ffffff, `single_stroke` on #101018, `single_stroke_width` 12 px, `matte_shape_grid` off.
- **Output**: `background_color` #101018, `background_opacity` 100%, `blend_mode` Normal (Normal/Multiply/Screen/Add/Overlay/Soft Light), `blend_with_original` 100%, `random_seed` 1.

## Presets

- `vaporwave_grid` - magenta subdivided grid, neon outlines, circles, giant pink ring.
- `neon_lattice` - green grid, pink/cyan shapes, translucent blue cells on near-black.
- `bauhaus_blocks` - rotated thick black grid, triadic red/blue blocks, square cells on cream.
- `halftone_pop` - dense randomized red/orange circles and translucent orange dots on cream.
- `orbital_arrays` - rotated cyan/violet outlines, diamond cells, active effector, row oscillation.
- `checker_carnival` - staggered split-complementary jewels with checker wiggle.
- `single_hero_matte` - big gold star with coral stroke cutting the shape array around it.
- `acid_minimal` - black-on-cream geometric array, no cells or overlay.

## Tips

- No extra inputs; apply directly with `--effect-plugin com.themikudev.mainfx.universe_array_gun`. Use `--effect-preset vaporwave_grid` etc.
- Lower `background_opacity` to 0 so the generated layer composites over the source only where shapes/lines/cells exist; set `blend_with_original` below 100 for subtle overlays.
- Animate `grid_angle`, `shape_rotate`, `hue_offset`, `shape_count`, `random_seed`, or `single_size` for reveals; animation behavior already uses `time`, `animation_speed` and grouping.
- Clean-room notes: seven built-in SDF shapes replace vendor sprites/custom layers; no external assets. Monotone/Analogous/Triadic/etc. use HSV with hue offset and Lightness 1/2, saturation floor 0.65 when Color A is gray. Effector is a hard-edged rectangle. `matte_shape_grid` removes shape-grid pixels inside the Single Shape. Grid Style options are Grid (both axes) and Lines (horizontal only); no square/round corner switch.
- Fuel: single direct shader, zero passes/loops/inputs. Per pixel at most one cell and one shape site, a handful of `hash2` calls, up to 3 SDF evaluations, early-outs for every disabled component. Animation is deterministic via `time`; cost is constant per pixel.
