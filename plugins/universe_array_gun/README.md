# Array Gun

NinoCut MainFX effect `com.themikudev.mainfx.universe_array_gun` - clean-room remake of Maxon / Red Giant **Universe - Array Gun** (Universe | Motion Graphics, catalog `fx-rg-universe-array-gun`). Output: source-sized premultiplied `rgba8`.

Written from the public research notes (`research/parts/redgiant_u03.md`); no Red Giant code, binaries, sprites, presets or assets were used. Maxon documents many controls qualitatively but no formulas, defaults, ranges, color-scheme math, custom sprites or custom layers. Every formula, default, option list, preset and visual result here is an explicit clean-room choice.

## Behavior

Array Gun renders a procedural motion-graphics layer over the original source in one direct shader (no passes, loops, textures or extra inputs).

1. **Array framing.** A rectangle centered at `grid_position` (normalized frame position) has width `array_width * grid_scale_x/100` and height `array_height * grid_scale_y/100`, split into `columns x rows` cells. The whole array is rotated by `grid_angle` around its center. Everything except the Single Shape is drawn only inside this array rectangle.
2. **Background.** The layer accumulator starts with `background_color` at `background_opacity` (premultiplied).
3. **Cell Grid** (optional). One candidate cell per array cell, placed at the cell center shifted by `cell_offset` (in cell units). `cell_shape` is Square, Circle, Diamond, Triangle or Hexagon. Size is proportional to the cell when `match_grid_size` is on, else `cell_size` pixels wide; then `cell_aspect`, `cell_scale_random` (+/- percent), `cell_rotation`, `cell_rotation_random`, `cell_count` and `cell_opacity_random` apply. Color is either a per-cell Color A/B mix (`cell_use_shape_colors`) or `cell_fill_color`.
4. **Line Grid** (optional). Lines lie on integer cell boundaries. `grid_style = Grid` draws vertical and horizontal lines; `Lines` draws horizontal connections only. Each line uses signed-distance coverage with `grid_stroke_width` and `grid_color`. With `grid_subdivide`, a second finer grid of `grid_subdivide_x x grid_subdivide_y` per cell is drawn in `grid_sub_color` with `grid_sub_stroke_width`. `grid_opacity` scales both. (Clean-room: corners are antialiased by the min-distance rule; there is no separate square/round corner switch.)
5. **Shape Grid** (optional). Up to one shape per lattice site, centered at cell corners/intersections. Each site uses nearest-lattice coordinates; `stagger` shifts odd rows half a cell right. A site is populated with probability `shape_count/100` from a seeded hash. A second hash selects one of four shape slots (`shape_type_1..4`: Rectangle, Circle, Triangle, Diamond, Ring, Star, Plus). Size = `min(cellW, cellH) * 0.34 * shape_scale` with `shape_scale_random` (+/-), `shape_aspect` (horizontal stretch), `shape_rotate`, `shape_rotation_random`, and `shape_position_random` (percent of cell) per shape. Fill and stroke are rasterized with a one-pixel antialiased signed-distance edge.
   - **Color schemes** use Color A/Color B and `hue_offset`, `lightness_1`, `lightness_2`: `Color A`; `Color A/B` (random alternate); `Random A to B` (linear mix); `Monotone` (Color A hue, saturation raised to at least 0.65, value mix of Lightness 1/2); `Analogous` (hue +/- 0.0833); `Triadic` (+0, 1/3, 2/3); `Complementary` (+0 or +0.5); `Split Complementary` (+0, +5/12, +7/12); `Square` (+0, 1/4, 1/2, 3/4); `Individual Colors` (slot's `shape_fill_color_1..4`).
   - **Stroke.** `shape_stroke` outlines with `shape_stroke_width`; color follows the shape's scheme color when `stroke_uses_color_scheme` is on, otherwise `shape_stroke_color`. If both fill and stroke are off the shape is invisible.
   - **Opacity.** `shape_opacity` reduced randomly by `shape_opacity_random`, then modulated by animation/effector.
   - **Matte Shape Grid.** When `matte_shape_grid` is on, shape-grid fill/stroke pixels inside the single shape's coverage (fill and/or stroke) are removed; the single shape then draws over the cut-out array. This is a clean-room interpretation (original meaning is undocumented).
6. **Effector.** When `effector_enable` is on, shapes whose centers lie inside the rectangle centered at `effector_center` with `effector_width/height` percent of the frame receive a signed amount `mix(effector_min, effector_max, shapeHash)/100` in [-1, 1]. Enabled properties apply: `effect_size` (radius *= 1 + amount*size_amount/100), `effect_rotation` (degrees += amount*rotation_amount), `effect_position_x/y` (percent of cell), `effect_opacity` (opacity *= 1 + amount*opacity_amount/100). Hard-edged rectangle; no falloff.
7. **Animation.** `animation_behavior` None/Random/Oscillate/Wiggle produces a signed value `v` in [-1, 1] at `time * animation_speed`:
   - Random: new target each half-cycle from `hash2(i,j,step)` mapped to [-1, 1].
   - Oscillate: `sin(2*pi*t + phase)`.
   - Wiggle: `0.65*sin(2*pi*t + phase) + 0.35*sin(34.1*t + phase*1.7)`.
   - Grouping phase: All 0, Rows `j*0.71`, Columns `i*0.71`, Checker `(i+j) mod 2 * pi`, Random `hash*2*pi`.
   - Enabled amounts: `animate_size` (radius *= 1 + v*amount/100), `animate_rotation` (+ v*amount degrees), `animate_position_x/y` (v*amount/100 of cell), `animate_opacity` (opacity reaches `animate_opacity_amount%` at v=-1, full at v=+1).
8. **Single Shape** (optional). One large shape of `single_shape_type` at `single_position`, radius = `min(W,H)/2 * single_size/100`, with `single_aspect`, `single_rotate`, `single_opacity`, optional `single_fill`/`single_fill_color` and `single_stroke`/`single_stroke_color`/`single_stroke_width`. Drawn last, above everything.
9. **Output.** The array layer is treated as foreground over the source. Each channel uses `blend_mode` (Normal, Multiply, Screen, Add, Overlay, Soft Light at 50% gray identity) between source straight color and layer straight color, premultiplied over the source by layer alpha. `blend_with_original` (0..100%) mixes that composite with the untouched original.

`random_seed` re-seeds every randomized choice (counts, types, positions, sizes, rotations, opacities, colors, effector values, animation steps).

## Parameters (109, grouped)

Full labels, units and descriptions: `marketplace.json`. Key defaults/ranges:

| Group | Parameters (default, range) |
| --- | --- |
| Array | `grid_position` [0.5,0.5], `array_width` 1500 (16..8192 px), `array_height` 900 (16..8192 px), `columns` 12 (1..64), `rows` 9 (1..64). |
| Line Grid | `draw_grid` on, `grid_style` Grid/Lines, `grid_color` #44ff99, `grid_stroke_width` 2 (0.5..40 px), `grid_subdivide` off, `grid_subdivide_x/y` 2 (1..16), `grid_sub_color` #2a9955, `grid_sub_stroke_width` 1, `grid_scale_x/y` 100% (10..300), `grid_angle` 0 (-180..180), `grid_opacity` 100%. |
| Shape Grid | `draw_shape_grid` on, `color_a` #ff3366, `color_b` #33ccff, `color_scheme` Color A/B, `stroke_uses_color_scheme` on, `hue_offset` 0, `lightness_1/2` 35/85, `shape_scale` 100% (10..500), `shape_rotate` 0, `shape_aspect` 1 (0.25..4), `shape_position_random` 0, `shape_scale_random` 0, `shape_rotation_random` 0, `stagger` off, `shape_count` 85%, `shape_type_1..4` Rectangle/Circle/Triangle/Star, `shape_fill_color_1..4` #ff3366/#33ccff/#ffcc33/#66ff99, `shape_fill` on, `shape_stroke` off, `shape_stroke_color` #ffffff, `shape_stroke_width` 2, `shape_opacity` 100%, `shape_opacity_random` 0. |
| Effector | `effector_enable` off, `effector_center` [0.5,0.5], `effector_width/height` 30% (0..400), `effector_min/max` -100/100, `effect_size` on (amount 50%), `effect_rotation` on (90 deg), `effect_position_x/y` off (30% cell), `effect_opacity` off (30%). |
| Animation | `animation_behavior` None (None/Random/Oscillate/Wiggle), `animation_grouping` Rows, `animation_speed` 1 (-5..5), `animate_size` off (30%), `animate_rotation` off (45 deg), `animate_position_x/y` off (20% cell), `animate_opacity` off (20%). |
| Cell Grid | `draw_cell_grid` off, `cell_shape` Circle (Square/Circle/Diamond/Triangle/Hexagon), `cell_count` 100%, `cell_offset` [0,0], `match_grid_size` on, `cell_size` 80 px (2..1000), `cell_aspect` 1, `cell_rotation` 0, `cell_rotation_random` 0, `cell_use_shape_colors` off, `cell_fill_color` #223355, `cell_opacity` 60%, `cell_opacity_random` 0, `cell_scale_random` 0. |
| Single Shape | `draw_single_shape` off, `single_shape_type` Star, `single_position` [0.5,0.5], `single_size` 35% (1..200), `single_rotate` 0, `single_aspect` 1, `single_opacity` 100%, `single_fill` on (#ffffff), `single_stroke` on (#101018), `single_stroke_width` 12 px, `matte_shape_grid` off. |
| Output | `background_color` #101018, `background_opacity` 100%, `blend_mode` Normal (Normal/Multiply/Screen/Add/Overlay/Soft Light), `blend_with_original` 100%, `random_seed` 1 (0..100000). |

All numeric/color/vec2 params are animatable; booleans, ints and enums are not (in the manifest metadata). No extra inputs.

## Presets (8)

| Preset | Look |
| --- | --- |
| `vaporwave_grid` | 18x11 magenta grid with subdivisions, neon outlined Triangle/Diamond/Circle/Ring shapes, translucent circles, giant pink Ring overlay, #120626 background. |
| `neon_lattice` | 14x9 green grid, pink/cyan Color A/B shapes, translucent blue circular cells on #070b16. |
| `bauhaus_blocks` | 8x6 thick black grid rotated -6 deg, large triadic red/blue blocks, square cells on cream #f1e7d0. |
| `halftone_pop` | 32x18 halftone of randomized red/orange circles with Monotone palette, translucent orange cells, no grid, cream background, seed 7. |
| `orbital_arrays` | 16x12 grid rotated 12 deg, cyan/violet ring/star/plus/circle outlines, diamond cells, active effector zone and slow row-oscillating size/rotation/opacity, seed 8. |
| `checker_carnival` | 14x10 staggered split-complementary jewels with black strokes and checker-grouped Wiggle motion on #101820, seed 11. |
| `single_hero_matte` | Gold/coral shape array with a 46% gold Star + coral stroke matting the shape grid, seed 5. |
| `acid_minimal` | 10x7 black-on-cream geometric array, thick grid, 100% shapes, no cells/single shape. |

## Clean-room approximations and fuel

- Documented by Maxon: array framing (Position/Width/Height/Columns/Rows), Line Grid (style, grid/sub colors/widths, subdivisions, position, scales, angle, opacity), Shape Grid (colors A/B, 10 schemes, stroke scheme, hue/lightness settings, scale/rotate/aspect/randoms, stagger, count, four shape slots), Effector (center/size/min/max and per-property toggles/amounts), Animation (behavior, grouping, speed, per-property toggles/amounts), Cell Grid (shape, count, offset, grid match, size/aspect/rotation, shape-color reuse, fill color, opacity/randoms), Single Shape (type, position, size, rotation, aspect, opacity, fill/stroke, stroke width, Matte Shape Grid), background color/opacity, blend mode, blend-with-original and random seed.
- Clean-room substitutions and omissions: no external sprite library, custom layers, custom sprites, individual per-slot size/rotation/aspect/opacity/stroke subcontrols, or separate grid corner style. Shapes are seven built-in SDF geometries chosen from four slots; Individual Colors uses four declared fill colors rather than per-slot layers; schemes use HSV and Lightness 1/2 values; single shape matte cuts shape-grid coverage; default values and ranges are original; the options list for Grid Style is Grid/Lines.
- Color and alpha: layer compositing is premultiplied RGBA8; source alpha is preserved and the array layer composites over it with selected blend mode and mix.
- Fuel: one direct shader, no named passes, loops, buffers, state or extra inputs. Per pixel: hashes for at most one cell and one shape site, one SDF evaluation for cells/shapes/single (single always evaluated once for matte support), and early-outs skip disabled cell/line/subdivision/shape/single blocks. Constant small work per pixel; animation uses deterministic `time`, so fuel does not grow with resolution beyond the per-pixel budget.
