# Sapphire FilmBurn

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_filmburn` - a clean-room remake of the documented Boris FX Sapphire 2027 effect **S_FilmBurn** (Film Effects & Grain / Stylize), built only from public research notes and published control descriptions. No Boris FX source code, binaries or presets were used. Boris FX, Sapphire and FilmBurn are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

## Behavior

FilmBurn simulates film that did not move through the camera at speed: light leaks bleed around the frame, editorial leader/writing, sprocket holes, scratches, hairs, stains, dust and grain cover the image. This clean-room version is a procedural multi-pass NinoCut effect and works on any still or clip without external textures.

### Clean-room model

1. **Input / output**: the source is premultiplied RGBA; output is premultiplied RGBA8 at the same dimensions. The optional `mask` input, when `use_mask` is on, controls where the effect is applied (white = result, black = raw Source).
2. **Flashes (`f1_*`, `f2_*`, `f3_*`)**: each enabled flash is a procedural circle or regular polygon (`num_sides` 3..16) stretched along x, rotated, and moved over time (Linear drift or Wave oscillation, motion delay/amount/angle/freq). Brightness is modulated by noise and flicker. The radial inner-to-outer color blend is controlled by `midpoint`, and `softness` shapes the outer falloff. The three flash layers are combined and merged with the source according to `flashes_combine` (Normal, Add, Screen, Mult, Overlay).
3. **Leader**: persistence-quantized events select Countdown, Text or Sync Mark geometry around `leader_center`, with size/position variation, opacity, color, combine mode and optional glow. `leader_amount` below 1 is the probability that an event is visible.
4. **Writing**: events show horizontal text bars, vertical text columns or handwritten Wax Pencil sine strokes around `writing_center`. Each style supports persistence, amount probability, opacity, color, size/position variation, combine mode and glow.
5. **Edges**: 6-hole Vertical A or 10-hole Vertical B sprockets along both sides, or a single sprocket, centered/scaled by `edges_center`/`edges_size` with per-hole jitter from `vary_edges_pos`. Outline and center fill have independent colors, combine modes and shared glow.
6. **Scratches**: two independent groups, each rendering up to six vertical scratches. Widths vary per scratch, length maps to a 0.2..1.0 segment fraction, rough noise bends the line, gaps skip along the scratch, and weave drifts it sideways; area center/width place the group horizontally.
7. **Hairs and stains**: curved, optionally wiggling hair strands persist for `hairs_persistence` frames; stains are placed on a deterministic cell grid whose population follows `stains_density` (fractional density below 1 is a presence probability) with random sizes and a Color1/Color2 blend.
8. **Dust**: a deterministic cell grid places `dust_density` specks per frame with `dust_size`/`vary_dust_size`, opacity, Color1/Color2 blend and combine mode.
9. **Grain**: luminance-dependent grain mixes dark/mid/bright weights (`grain_amp_darks`, `grain_amp_mids`, `grain_amp_brights`); `grain_blur` blends sharp hash grain toward smoother value noise; `grain_mono` shares one pattern across channels.
10. **Glow and mask**: `glow_width` plus red/green/blue multipliers modulate element glow. The optional mask is converted from Luma or Alpha, optionally inverted, blurred by a 5-tap separable Gaussian approximation (`blur_mask` pixels), and used to interpolate between raw Source and the processed result.

### Clean-room approximations and omitted controls

- The research notes describe controls and defaults but not the internal shader. Flash shape noise, falloff curves, leader/writing glyph geometry, scratch mapping, stain/dust cell grids, hair curves, grain noise and glow falloff are clean-room parameterizations chosen by MainFX.
- `Scratches Roughness` varies horizontal position instead of alpha; `Edges` holes are rounded slots; `Writing` text styles are stylized bar/column textures rather than a font. These preserve the documented control intent without external assets.
- Adjusting `Use Mask` is a MainFX convenience wrapper for the documented Mask input (default None). Shared host controls (Load/Save Preset, Mocha, Compare Mode, GPU Rendering, beat/reactor tools) are not exposed.
- Documented numeric ranges are used where stated; ranges that the public notes mark "any" or "0 or greater" are bounded by the parameter model (for example Brightness -5..10, Size 0..10, Scratches Width 0..10 relative, Blur Mask pixels).

## Parameters

Total: 164 typed parameters (maximum 256).

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| `f1_enable` | bool | true | true / false | Turns the procedural light-leak flash 1 on or off. |
| `f1_size` | float | 1.5 | 0..10 relative | Radius of flash 1 in frame-minor-dimension units. |
| `f1_stretch` | float | 1.7 | 0..20 ratio | Horizontal stretch of flash 1 before rotation. |
| `f1_rotation` | float | 28 | -180..360 degrees | Rotation of flash 1 in degrees. |
| `f1_brightness` | float | 1.1 | -5..10 x | Brightness multiplier of flash 1; values <= 0 disable its contribution. |
| `f1_center` | vec2 | [-2.25, 0] | - | Center of flash 1 in frame-minor-dimension units from frame center. |
| `f1_outer_color` | color | "#ff561b" | - | Outer edge color of flash 1. |
| `f1_inner_color` | color | "#3740ff" | - | Inner core color of flash 1. |
| `f1_midpoint` | float | 0.65 | 0..1 0..1 | Radial midpoint of the inner-to-outer color transition in flash 1. |
| `f1_softness` | float | 1.75 | 0..5 relative | Edge softness of flash 1; larger values give a wider feathered falloff. |
| `f1_shape` | enum | "Circle" | Circle / Polygon | Shape of flash 1: circle or regular polygon. |
| `f1_num_sides` | int | 6 | 3..16 sides | Number of polygon sides for flash 1 (no effect when Shape is Circle). |
| `f1_noise_amp` | float | 0 | 0..8 x | Amplitude of procedural noise modulating the brightness of flash 1. |
| `f1_noise_freq` | float | 1 | 0..200 x | Frequency of the noise in flash 1; 0 freezes a constant per-flash noise value. |
| `f1_noise_freq_rel_y` | float | 1 | 0..200 x | Relative vertical frequency of the noise in flash 1. |
| `f1_flicker_amp` | float | 0 | 0..8 x | Amplitude of temporal brightness flicker in flash 1. |
| `f1_flicker_freq` | float | 5 | 0..100 Hz | Temporal flicker frequency of flash 1. |
| `f1_motion_style` | enum | "Linear" | Linear / Wave | Motion over time for flash 1: Linear drift or Wave oscillation. |
| `f1_motion_amount` | float | 5 | 0..100 relative | Travel distance of the center of flash 1 over time. |
| `f1_motion_angle` | float | 0 | 0..360 degrees | Direction the flash 1 center moves away from its start position. |
| `f1_motion_freq` | float | 0.5 | 0..100 Hz | Frequency of Wave motion for flash 1. |
| `f1_motion_delay` | float | 0 | 0..100 s | Delay before flash 1 starts moving. |
| `f2_enable` | bool | true | true / false | Turns the procedural light-leak flash 2 on or off. |
| `f2_size` | float | 1.16 | 0..10 relative | Radius of flash 2 in frame-minor-dimension units. |
| `f2_stretch` | float | 1 | 0..20 ratio | Horizontal stretch of flash 2 before rotation. |
| `f2_rotation` | float | 0 | -180..360 degrees | Rotation of flash 2 in degrees. |
| `f2_brightness` | float | 1.9 | -5..10 x | Brightness multiplier of flash 2; values <= 0 disable its contribution. |
| `f2_center` | vec2 | [-0.5, 0] | - | Center of flash 2 in frame-minor-dimension units from frame center. |
| `f2_outer_color` | color | "#4655f6" | - | Outer edge color of flash 2. |
| `f2_inner_color` | color | "#660099" | - | Inner core color of flash 2. |
| `f2_midpoint` | float | 0.5 | 0..1 0..1 | Radial midpoint of the inner-to-outer color transition in flash 2. |
| `f2_softness` | float | 2 | 0..5 relative | Edge softness of flash 2; larger values give a wider feathered falloff. |
| `f2_shape` | enum | "Circle" | Circle / Polygon | Shape of flash 2: circle or regular polygon. |
| `f2_num_sides` | int | 5 | 3..16 sides | Number of polygon sides for flash 2 (no effect when Shape is Circle). |
| `f2_noise_amp` | float | 0 | 0..8 x | Amplitude of procedural noise modulating the brightness of flash 2. |
| `f2_noise_freq` | float | 1 | 0..200 x | Frequency of the noise in flash 2; 0 freezes a constant per-flash noise value. |
| `f2_noise_freq_rel_y` | float | 1 | 0..200 x | Relative vertical frequency of the noise in flash 2. |
| `f2_flicker_amp` | float | 0 | 0..8 x | Amplitude of temporal brightness flicker in flash 2. |
| `f2_flicker_freq` | float | 5 | 0..100 Hz | Temporal flicker frequency of flash 2. |
| `f2_motion_style` | enum | "Wave" | Linear / Wave | Motion over time for flash 2: Linear drift or Wave oscillation. |
| `f2_motion_amount` | float | 1.7 | 0..100 relative | Travel distance of the center of flash 2 over time. |
| `f2_motion_angle` | float | 0 | 0..360 degrees | Direction the flash 2 center moves away from its start position. |
| `f2_motion_freq` | float | 0.5 | 0..100 Hz | Frequency of Wave motion for flash 2. |
| `f2_motion_delay` | float | 0 | 0..100 s | Delay before flash 2 starts moving. |
| `f3_enable` | bool | true | true / false | Turns the procedural light-leak flash 3 on or off. |
| `f3_size` | float | 1.42 | 0..10 relative | Radius of flash 3 in frame-minor-dimension units. |
| `f3_stretch` | float | 5 | 0..20 ratio | Horizontal stretch of flash 3 before rotation. |
| `f3_rotation` | float | 112 | -180..360 degrees | Rotation of flash 3 in degrees. |
| `f3_brightness` | float | 0.5 | -5..10 x | Brightness multiplier of flash 3; values <= 0 disable its contribution. |
| `f3_center` | vec2 | [0, -2.34] | - | Center of flash 3 in frame-minor-dimension units from frame center. |
| `f3_outer_color` | color | "#c34932" | - | Outer edge color of flash 3. |
| `f3_inner_color` | color | "#ccc4fb" | - | Inner core color of flash 3. |
| `f3_midpoint` | float | 1 | 0..1 0..1 | Radial midpoint of the inner-to-outer color transition in flash 3. |
| `f3_softness` | float | 0.21 | 0..5 relative | Edge softness of flash 3; larger values give a wider feathered falloff. |
| `f3_shape` | enum | "Polygon" | Circle / Polygon | Shape of flash 3: circle or regular polygon. |
| `f3_num_sides` | int | 8 | 3..16 sides | Number of polygon sides for flash 3 (no effect when Shape is Circle). |
| `f3_noise_amp` | float | 1.74 | 0..8 x | Amplitude of procedural noise modulating the brightness of flash 3. |
| `f3_noise_freq` | float | 0 | 0..200 x | Frequency of the noise in flash 3; 0 freezes a constant per-flash noise value. |
| `f3_noise_freq_rel_y` | float | 1 | 0..200 x | Relative vertical frequency of the noise in flash 3. |
| `f3_flicker_amp` | float | 0 | 0..8 x | Amplitude of temporal brightness flicker in flash 3. |
| `f3_flicker_freq` | float | 5 | 0..100 Hz | Temporal flicker frequency of flash 3. |
| `f3_motion_style` | enum | "Linear" | Linear / Wave | Motion over time for flash 3: Linear drift or Wave oscillation. |
| `f3_motion_amount` | float | 3.6 | 0..100 relative | Travel distance of the center of flash 3 over time. |
| `f3_motion_angle` | float | 90 | 0..360 degrees | Direction the flash 3 center moves away from its start position. |
| `f3_motion_freq` | float | 1 | 0..100 Hz | Frequency of Wave motion for flash 3. |
| `f3_motion_delay` | float | 0.4 | 0..100 s | Delay before flash 3 starts moving. |
| `flashes_combine` | enum | "Add" | Normal / Add / Screen / Mult / Overlay | How the combined three-flash layer is composited with the source: Normal, Add, Screen, Mult or Overlay. |
| `leader_enable` | bool | false | true / false | Turns on or off procedural film-leader elements. |
| `leader_style` | enum | "Sync Mark" | Countdown / Text / Sync Mark | Style of the leader element: Countdown clock mark, Text X/bar mark or Sync Mark crosshair circle. |
| `leader_amount` | float | 0.5 | 0..1 probability | Probability that a leader persistence event is visible (1 = every event). |
| `leader_persistence` | float | 4 | 1..100 frames | Number of consecutive frames each leader element persists. |
| `leader_opacity` | float | 0.4 | 0..1 opacity | Opacity of the leader elements. |
| `leader_center` | vec2 | [0, 0] | - | Center of the leader elements in normalized frame coordinates (-1..1 from frame center). |
| `leader_size` | float | 1.4 | 0.01..10 relative | Size of the leader elements. |
| `vary_leader_size` | float | 0 | 0..10 relative | Random variation of the leader size per persistence event. |
| `vary_leader_pos` | vec2 | [0, 0] | - | Random position variation of the leader elements in normalized coordinates. |
| `leader_color` | color | "#ffffff" | - | Color of the leader elements. |
| `leader_glow_brightness` | float | 0 | 0..8 x | Brightness of the soft glow around leader elements; requires Glow Width > 0. |
| `leader_combine` | enum | "Normal" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How the leader layer is combined with the image. |
| `leader_seed` | float | 0.125 | 0..100 seed | Random seed for the leader pattern sequence. |
| `writing_enable` | bool | false | true / false | Turns on or off procedural writing on the film. |
| `writing_style` | enum | "Wax Pencil" | Horizontal Text / Vertical Text / Wax Pencil | Style of film writing: Horizontal Text, Vertical Text or handwritten Wax Pencil strokes. |
| `writing_amount` | float | 1 | 0..1 probability | Probability that a writing persistence event is visible (1 = every event). |
| `writing_persistence` | float | 7 | 1..100 frames | Number of consecutive frames each writing element persists. |
| `writing_opacity` | float | 0.5 | 0..1 opacity | Opacity of the writing elements. |
| `writing_center` | vec2 | [0.741, -0.383] | - | Center of the writing elements in normalized frame coordinates (-1..1 from frame center). |
| `writing_size` | float | 1 | 0.01..10 relative | Size of the writing elements. |
| `vary_writing_size` | float | 0 | 0..10 relative | Random size variation of writing per persistence event. |
| `vary_writing_pos` | vec2 | [0, 0.7] | - | Random position variation of writing elements in normalized coordinates. |
| `writing_color` | color | "#3d3d3d" | - | Color of the writing elements. |
| `writing_glow_brightness` | float | 1.2 | 0..8 x | Brightness of the soft glow around writing elements; requires Glow Width > 0. |
| `writing_combine` | enum | "Overlay" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How the writing layer is combined with the image. |
| `writing_seed` | float | 0.125 | 0..100 seed | Random seed for the writing pattern sequence. |
| `edges_enable` | bool | false | true / false | Turns on or off the sprocket holes and other film-edge elements. |
| `edges_style` | enum | "Sprockets Vertical B" | Sprockets Vertical A / Sprockets Vertical B / Single Vertical Sprocket | Sprocket layout: 6-hole Vertical A, 10-hole Vertical B, or one scaled/positioned single sprocket. |
| `edges_center` | vec2 | [0, 0] | - | Center of the sprocket elements in normalized frame coordinates (-1..1 from frame center). |
| `edges_size` | float | 1.13 | 0.01..10 relative | Scale of the sprocket holes. |
| `vary_edges_pos` | vec2 | [0, 0.01] | - | Random per-hole variation of sprocket position (x horizontal, y vertical in cell units). |
| `edges_outline_color` | color | "#ffffff" | - | Color of the sprocket outline/rim. |
| `edges_center_color` | color | "#000000" | - | Fill color of the sprocket holes. |
| `edges_glow_brightness` | float | 0 | 0..8 x | Brightness of the soft glow around sprocket outlines; requires Glow Width > 0. |
| `edges_outline_combine` | enum | "Normal" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How the sprocket outline is combined with the image. |
| `edges_center_combine` | enum | "Normal" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How the sprocket hole fill is combined with the image. |
| `scratches_enable` | bool | true | true / false | Turns on or off procedural film scratches. |
| `scratches1_amount` | float | 0.5 | 0..20 lines | Amount of first-group scratches (scaled to up to six rendered lines). |
| `scratches2_amount` | float | 0.5 | 0..20 lines | Amount of second-group scratches (scaled to up to six rendered lines). |
| `scratches1_length` | float | 3 | 0..100 relative | Length of first-group scratches; mapped to a 0.2..1.0 vertical segment fraction. |
| `scratches2_length` | float | 9 | 0..100 relative | Length of second-group scratches; mapped to a 0.2..1.0 vertical segment fraction. |
| `scratches_width` | float | 0.03 | 0..10 relative | Width of all scratches scaled to frame width. |
| `vary_scratches_width` | float | 1 | 0..1 0..1 | Per-scratch width variation; 0 makes all scratches the same width. |
| `scratches_opacity` | float | 1 | 0..1 opacity | Opacity of all scratches. |
| `scratches_roughness` | float | 0.5 | 0..20 relative | High-frequency horizontal wobble of the scratch lines. |
| `scratches_rough_freq` | float | 150 | 0.01..5000 cycles | Spatial frequency of scratch roughness. |
| `gaps` | float | 0.11 | 0..1 0..1 | How often scratches skip along their length. |
| `gaps_frequency` | float | 150 | 0..5000 cycles | Spatial frequency of scratch gaps. |
| `scratches_area_center` | float | 0 | -4..4 - | Horizontal center of the scratch area: 0 frame center, -1 left edge, 1 right edge. |
| `scratches_area_width` | float | 1.15 | 0..4 - | Width of the scratch-covered area; 1 covers the full frame. |
| `weave_amount` | float | 0 | 0..4 frame widths | Average side-to-side weave of each scratch in frame widths; 0 gives straight vertical scratches. |
| `weave_frequency` | float | 0.01 | 0.01..100 cycles | Weave speed in cycles per frame. |
| `scratches1_color` | color | "#000000" | - | Color of first-group scratches. |
| `scratches2_color` | color | "#3b3b3b" | - | Color of second-group scratches. |
| `scratches_combine` | enum | "Normal" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How scratches are combined with the image. |
| `hairs_stains_enable` | bool | true | true / false | Turns on or off hairs stuck on the projector and film stains. |
| `hairs_amount` | float | 1.5 | 0..20 hairs | Number of hairs; rendered up to six curved strands. |
| `hairs_persistence` | float | 4.5 | 0.1..100 frames | Number of frames each hair persists before a new pattern event. |
| `hairs_wiggle_amp` | float | 0 | 0..10 relative | Random movement and stretching of each hair. |
| `hairs_wiggle_freq` | float | 1 | 0..100 Hz | Frequency of hair wiggle over time. |
| `hairs_size` | float | 1 | 0.01..10 relative | Scales the width and length of hairs. |
| `vary_hairs_size` | float | 1 | 0..5 relative | Size variation from one hair to the next. |
| `hairs_opacity` | float | 0.3 | 0..1 opacity | Opacity of hairs. |
| `hairs_color` | color | "#000000" | - | Color of hairs. |
| `hairs_combine` | enum | "Normal" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How hairs are combined with the image. |
| `stains_density` | float | 0.5 | 0..30 stains | Stain count per frame; a fractional value below 1 is the probability of a single stain. |
| `stains_size` | float | 0.5 | 0..10 relative | Size of film stains. |
| `vary_stains_size` | float | 0 | 0..5 relative | Random variation of stain sizes. |
| `stains_opacity` | float | 0.5 | 0..1 opacity | Opacity of stains. |
| `stains_color1` | color | "#000000" | - | Beginning of the stain color range. |
| `stains_color2` | color | "#151818" | - | End of the stain color range; each stain picks a random blend between Color1 and Color2. |
| `stains_combine` | enum | "Overlay" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How stains are combined with the image. |
| `dust_enable` | bool | true | true / false | Turns on or off film dust specks. |
| `dust_density` | float | 140 | 0..2000 specks | Average number of dust pieces per frame; fractional values below 1 act as a single-speck probability. |
| `dust_size` | float | 0.3 | 0..10 relative | Scales the size of dust specks. |
| `vary_dust_size` | float | 0.2 | 0..5 relative | Size variation from one dust speck to the next. |
| `dust_opacity` | float | 0.5 | 0..1 opacity | Opacity of dust specks. |
| `dust_color1` | color | "#fffefe" | - | Beginning of the dust color range. |
| `dust_color2` | color | "#8a8a8a" | - | End of the dust color range; each speck blends randomly between Color1 and Color2. |
| `dust_combine` | enum | "Normal" | Normal / Add / Screen / Mult / Overlay / Stencil Luma | How dust is combined with the image. |
| `grain_enable` | bool | true | true / false | Turns on or off film grain. |
| `grain_amp` | float | 1 | 0..2 x | Amplitude of film grain added to the result; 0 disables grain. |
| `grain_size` | float | 1 | 0.001..100 pixels | Scale of the grain; increase to match resolution changes. |
| `grain_blur` | float | 0.00208 | 0..1 relative | Smooths grain between sharp per-cell noise and softer value noise (coarser grain). |
| `grain_amp_darks` | float | 2 | 0..2 x | Relative grain amount in dark regions. |
| `grain_amp_mids` | float | 1 | 0..2 x | Relative grain amount in midtone regions. |
| `grain_amp_brights` | float | 0.5 | 0..2 x | Relative grain amount in bright regions. |
| `grain_mono` | bool | false | true / false | When enabled, the same grain pattern is used for red, green and blue channels. |
| `glow_width` | float | 0.208 | 0..10 relative | Width of the soft glow around leader, writing and edge elements. |
| `glow_width_blue` | float | 1 | 0..8 x | Relative blue glow width multiplier. |
| `glow_width_green` | float | 1 | 0..8 x | Relative green glow width multiplier. |
| `glow_width_red` | float | 1 | 0..8 x | Relative red glow width multiplier. |
| `seed` | float | 0.123 | 0..100000 seed | Random seed; different values give repeatable but different damage patterns. |
| `use_mask` | bool | false | true / false | When on and the optional mask input is connected, blend the effect result with the raw Source using the mask. |
| `mask_use` | enum | "Luma" | Luma / Alpha | How the mask input is converted to monochrome: luma of RGB or the alpha channel. |
| `blur_mask` | float | 0.05 | 0..100 pixels | Blurs the mask input before blending (5-tap separable Gaussian approximation). |
| `invert_mask` | bool | false | true / false | Inverts the mask so the effect is applied where the mask is black instead of white. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `mask` | image | no | Optional matte input; only used when `use_mask` is true. White = effect result, black = raw Source. |

## Presets

| Preset | Description | Key settings |
| --- | --- | --- |
| `classic_burn` | Default three-flash additive burn with all physical film damage, scratches, hairs, dust and grain active. | flashes_combine=Add, scratches_enable=true, hairs_stains_enable=true, dust_enable=true, grain_enable=true, grain_mono=false |
| `silent_leader` | Countdown leader mark on every event with heavier glow, monochrome grain and lighter dust. | leader_enable=true, leader_style=Countdown, leader_amount=1, leader_persistence=6, leader_opacity=0.75, leader_size=1.7, leader_glow_brightness=1.6, writing_enable=false, grain_mono=true, grain_amp=1.2, dust_density=90 |
| `wax_notes_and_sprockets` | Wax-pencil editorial notes and 10-hole vertical sprockets with soft white edge glow. | writing_enable=true, writing_style=Wax Pencil, writing_amount=1, writing_persistence=10, writing_opacity=0.65, writing_center=[0.55,-0.2], writing_glow_brightness=2, edges_enable=true, edges_style=Sprockets Vertical B, edges_size=1.2, edges_glow_brightness=0.8, seed=0.42 |
| `heavy_damage` | Dense scratches with gaps and weave, more wiggly hairs, larger stains and plentiful dust. | scratches1_amount=1.2, scratches2_amount=1, gaps=0.35, gaps_frequency=90, weave_amount=0.02, weave_frequency=0.03, hairs_amount=2.5, hairs_wiggle_amp=0.6, hairs_size=1.3, stains_density=2.5, stains_size=0.8, dust_density=260, dust_size=0.45, dust_opacity=0.7, scratches_area_center=-0.1, scratches_area_width=1.35 |
| `clean_flash_only` | Only the three procedural light leaks combined with Screen; all physical damage and grain disabled. | scratches_enable=false, hairs_stains_enable=false, dust_enable=false, grain_enable=false, flashes_combine=Screen, f1_brightness=1.2, f2_brightness=1.5, f3_brightness=0.8 |
| `faded_archival` | Faded one-sided burn with coarse monochrome grain, stains and dust; no leader or edges. | f2_enable=false, f3_enable=false, f1_brightness=0.85, flashes_combine=Screen, grain_mono=true, grain_amp=1.4, grain_blur=0.004, grain_amp_darks=1.4, stains_density=1.5, stains_size=0.7, dust_density=180, dust_size=0.35, seed=0.777 |
| `countdown_text_frame` | Countdown leader, vertical text writing and glowing sprockets with scratches off for a title-card look. | leader_enable=true, leader_style=Countdown, leader_amount=1, leader_persistence=12, leader_size=1.8, leader_opacity=0.85, leader_glow_brightness=2, writing_enable=true, writing_style=Vertical Text, writing_center=[0.62,0], writing_opacity=0.7, edges_enable=true, edges_style=Sprockets Vertical A, edges_size=1.15, scratches_enable=false, grain_amp=0.6, seed=0.9 |

## Fuel budget and verification

The SDK 1.8.0 per-call budget is `min(2,000,000,000, 200,000,000 + width*height*1024)`. Passes: `fb_mask_prep`, `fb_mask_blur_h`, `fb_mask_blur_v`, `fb_base` and `fb_finish` (5 passes total, under the 8-pass limit). Mask blur loops run only when `use_mask` is on and a mask is connected; flash loops are unrolled per flash (no loops); the finish pass runs closed-form flash/sprocket/grid math plus bounded scratch and hair loops capped at 6+6 scratch lines and 6 hairs. Fuel use is bounded by fixed per-pixel arithmetic and these caps, and never scales with resolution beyond the pixel count. Build validated with SDK 1.8.0 `Build.exe --check` and `--out ... --no-package`; render validation is left to the suite harness.

License MIT.
