# BCC Reframer

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_reframer` (catalog slug `bcc_reframer`, type effect). Clean-room remake of BCC Reframer (Boris FX Continuum 2027, BCC Image Restoration category, catalog slug `bcc_reframer`).

## Clean-room note

Public Boris FX documentation (BCC Reframer page and Continuum 2027 effects list, as recorded in `third_continuum.md`) was consulted only for the documented groups and controls (Foreground Setup, Foreground Transforms, Foreground Effects, Background Setup, Background Transforms, Background Effects) and the described workflows (vertical footage in a landscape frame, crop source padding, Interpret Source rotation, BG Scale Master to fill the width, blurred copy of the clip filling the sides, Mirror duplicating the image on either side of the FG). Internal algorithms, resampling filters, defaults and ranges are undocumented; every formula, bound, default and preset here is a clean-room choice. Controls not listed in this manifest are intentionally omitted rather than faked.

## Behavior and formulas

- **Pass `rf_bg` (rgba32f)**: builds the background fill at every output pixel. Output coordinates are optionally quantized to `BG Mosaic` blocks (`(floor(x/m)+0.5)*m-0.5`), then inverse-transformed around the frame center: subtract `BG Position * frame size`, inverse-rotate by `-BG Rotate`, divide by `BG Scale Master * BG Scale X/Y` (each in percent / 100), and add the frame center back.
- **Source Options** map the transformed coordinates `(ux, uy)` to background source coordinates `(u, v)` (in the chosen background image's own pixel size `bw x bh`):
-   - `Scale`: proportional frame mapping `u = ux * bw/width`, `v = uy * bh/height` (1:1 identity for same-size source; uniform zoom comes from BG Scale Master, as in the documented workflow).
-   - `Stretch`: non-uniform stretch of the cropped source rectangle over the frame: `u = cwx + ux/(width-1) * (bw - 2*cwx)`, `v = chy + uy/(height-1) * (bh - 2*chy)` with `cwx = Crop Source Width/100 * bw`, `chy = Crop Source Height/100 * bh`.
-   - `Mirror`: offsets from the FG center (in FG logical units, divided by total FG scale) are triangle-folded in the logical cropped FG rectangle (`f(a) = L - |mod(a, 2L) - L|`, sign kept), inverse-rotated by Interpret Source and added to the background center, tiling mirrored copies of the FG region on both sides of the FG.
- **Background source**: the optional `background` input when available (`--effect-input background=<image>`), otherwise `source`; sampled bilinearly with clamp wrap. `BG Tint` multiplies straight RGB, then `BG Color Correction` applies contrast `c` around 0.5 and brightness `2^(BG Brightness/50)` (i.e. -100..100 % = 0.25x..4x); result re-premultiplied.
- **BG Blur (final shader)**: 5-tap cross blur of the `rf_bg` pass (center 0.36, four axis neighbours 0.16 at radius `BG Blur * 0.5` px, bilinear clamped); `BG Blur = 0` reads only the center pass value.
- **Foreground geometry**: the crop rectangle in raw source pixels is `[cwx, W-cwx] x [chy, H-chy]` with half extents `hw = W/2 - cwx`, `hh = H/2 - chy` around the source center. Interpret Source rotates the cropped content by 0/90/-90/180 degrees, swapping logical half extents for ±90. Total FG scale `s = FG Scale Master Pre/100 * FG Scale Master/100`; FG center = frame center + `(FG Position Pre + FG Position Post) * frame size`; post rotation `FG Rotate` is applied about the FG center. An output pixel is mapped by inverse post rotation, division by `s`, and inverse Interpret Source rotation to a bilinear source sample (clamp wrap).
- **FG edge blending**: coverage is 0 outside the logical crop rectangle `|lx| <= lhw, |ly| <= lhh`; inside, each axis feathers over `FG Blend Edges/100 * 0.5 * logical half extent` with `1 - smoothstep(half - feather, half, |coord|)`. With `FG Blend Edges = 0` the edge is a hard rectangle.
- **FG Blur**: when `FG Blur > 0`, the foreground sample is softened by a 5-tap cross blur in logical FG space (center 0.36, neighbours 0.16 at output radius `FG Blur * 0.5 px / s`), so blur size is constant in output pixels; blended taps clamp at the source borders.
- **FG Drop Shadow**: a black shadow with opacity `FG Drop Shadow/100` is placed behind the FG at a fixed offset `(0.015, 0.02) * min(W, H)` px, sampling the source alpha at the offset FG location with edge feather `max(FG Blend Edges/100, 0.25)` (half of the logical half extent).
- **Composite**: shadow darkens the background (`bg_rgb *= 1 - shadow_a`, `bg_a = shadow_a + bg_a*(1 - shadow_a)`), then premultiplied FG is composited `over` the background: `out = fg + bg*(1 - fg_a)`, `out_a = fg_a + bg_a*(1 - fg_a)`; RGB clamped to `[0, out_a]`.
- **Early-out**: when every framing control is at its neutral default (no crop, Interpret Source 0, FG pre/post scale 100, zero positions, zero FG rotate/blend/blur/shadow, Source Options Scale, no alternate background, BG scale master/X/Y 100, zero BG position/rotate/blur/mosaic, white BG tint, zero BG brightness, BG contrast 100) the shader returns the source unchanged.
- **GPU Rendering**: documented compatibility enum only; all options use the same deterministic f32 RGBA8 path.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| source_options | enum | `"Scale"` | Scale, Stretch, Mirror | Background Setup | How the background is filled: Scale = uniform frame mapping (use BG Scale Master to zoom), Stretch = non-uniform stretch of the cropped FG source rectangle over the frame, Mirror = mirrored tiling of the FG region on both sides of the FG. |
| crop_source_width | float | `0` | 0..45 (%) | Foreground Setup | Crops this percentage from both the left and right edges of the source (removes padding; leaves the center 100 - 2*value percent). Used for the FG and for Stretch/Mirror background mapping. |
| crop_source_height | float | `0` | 0..45 (%) | Foreground Setup | Crops this percentage from both the top and bottom edges of the source (leaves the center 100 - 2*value percent). |
| interpret_source | enum | `"0"` | 0, 90, -90, 180 | Foreground Setup | Rotates the cropped FG content by 0, 90 (clockwise), -90 (counter-clockwise) or 180 degrees so horizontal footage can be treated as vertical (logical half extents swap for ±90). |
| fg_scale_master_pre | float | `100` | 10..400 (%) | Foreground Setup | Uniform pre-scale of the foreground before the post transforms (multiplies with FG Scale Master). |
| fg_position_pre | vec2 | `[0,0]` | vec2 | Foreground Setup | Foreground position offset before the post transforms, as frame fractions (x right, y down). |
| fg_scale_master | float | `100` | 10..400 (%) | Foreground Transforms | Uniform post-scale of the foreground (multiplies with FG Scale Master Pre). |
| fg_position_post | vec2 | `[0,0]` | vec2 | Foreground Transforms | Foreground position offset applied after scaling/rotation, as frame fractions (x right, y down). |
| fg_rotate_post | float | `0` | -180..180 (degrees) | Foreground Transforms | Rotation of the foreground about its center after scaling. |
| fg_blend_edges | float | `0` | 0..100 (%) | Foreground Effects | Softens the foreground rectangle edges: feathers each axis over Blend Edges/100 * 50 % of its logical half extent. 0 = hard edge. |
| fg_blur | float | `0` | 0..100 (%) | Foreground Effects | Softens the foreground with a 5-tap cross blur at output radius Blur * 0.5 px. 0 skips the extra taps. |
| fg_drop_shadow | float | `0` | 0..100 (%) | Foreground Effects | Adds a black drop shadow behind the foreground at fixed offset (1.5%, 2.0%) * min(W,H) px with soft edges (at least 25% feather). 0 disables. |
| bg_scale_master | float | `100` | 10..400 (%) | Background Transforms | Uniform background scale (e.g. 200 fills the width of the frame with a background zoomed to double size). |
| bg_scale_x | float | `100` | 10..400 (%) | Background Transforms | Horizontal background scale multiplier applied on top of BG Scale Master. |
| bg_scale_y | float | `100` | 10..400 (%) | Background Transforms | Vertical background scale multiplier applied on top of BG Scale Master. |
| bg_position | vec2 | `[0,0]` | vec2 | Background Transforms | Background position offset as frame fractions (x right, y down). |
| bg_rotate | float | `0` | -180..180 (degrees) | Background Transforms | Rotation of the background about the frame center in degrees. |
| bg_blur | float | `0` | 0..100 (%) | Background Effects | Applies a 5-tap cross blur to the background fill at radius Blur * 0.5 px (center 0.36, neighbours 0.16). 0 reads the center only. |
| bg_mosaic | float | `0` | 0..200 (pixels) | Background Effects | Pixelates the background into square blocks of this many pixels (quantizes BG sampling coordinates). Values below 1 disable mosaic. |
| bg_tint | color | `#ffffff` | color | Background Effects | Multiplicative color tint applied to straight background RGB (white = neutral). |
| bg_brightness | float | `0` | -100..100 (%) | Background Effects | Background color-correction brightness: gain = 2^(Brightness/50), i.e. -100..100 % maps to 0.25x..4x. |
| bg_contrast | float | `100` | 0..200 (%) | Background Effects | Background color-correction contrast around 0.5 (100 = neutral, 0 = flat gray, 200 = double contrast). |
| gpu_rendering | enum | `"Default"` | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented compatibility control. NinoCut WASM renders one deterministic f32 RGBA8 path for every option. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| portrait_landscape_fill | Crops a centered portrait strip, fills the sides with a zoomed blurred copy of the clip. | `{"source_options":"Scale","crop_source_width":32,"crop_source_height":0,"interpret_source":"0","fg_scale_master_pre":100,"fg_scale_master":100,"fg_blend_edges":8,"bg_scale_master":180,"bg_blur":30}` |
| vertical_mirror | Mirrors the cropped center region into both side panels. | `{"source_options":"Mirror","crop_source_width":28,"crop_source_height":0,"fg_scale_master_pre":100,"fg_scale_master":100,"fg_blend_edges":5,"bg_blur":10}` |
| stretch_blur_fill | Stretches the cropped region across the background, blurred and slightly darkened. | `{"source_options":"Stretch","crop_source_width":30,"crop_source_height":0,"fg_blend_edges":6,"bg_blur":35,"bg_brightness":-15}` |
| rotate_fill_180 | 180-degree background fill behind a cropped FG, zoomed and blurred. | `{"source_options":"Scale","crop_source_height":25,"fg_blend_edges":6,"bg_scale_master":140,"bg_rotate":180,"bg_blur":20}` |
| tilted_card | Tilted cropped foreground card with soft edges and drop shadow over a tinted blurred background. | `{"source_options":"Scale","crop_source_width":25,"crop_source_height":10,"fg_scale_master_pre":85,"fg_rotate_post":-6,"fg_blend_edges":6,"fg_drop_shadow":45,"bg_scale_master":130,"bg_blur":28,"bg_tint":"#9fb4ff","bg_brightness":-20}` |
| mosaic_bg | Pixelated stretched background behind a cropped foreground. | `{"source_options":"Stretch","crop_source_width":30,"fg_blend_edges":4,"bg_mosaic":24,"bg_contrast":120}` |
| rotated_vertical | Interprets rotated footage as vertical and centers it over a blurred fill. | `{"source_options":"Scale","crop_source_width":0,"crop_source_height":0,"interpret_source":"90","fg_scale_master_pre":55,"fg_blend_edges":5,"bg_scale_master":150,"bg_blur":24}` |
| hd_to_uhd_detail | Upscales the foreground to 125 % over a matching zoomed fill. | `{"source_options":"Scale","fg_scale_master":125,"bg_scale_master":125,"bg_blur":0}` |

## Inputs and output

Implicit `source` plus optional `background` (`role: background`, `required: false`, bilinear, clamp-wrapped, sampled in its own dimensions). `rgba8`, `dimensions: same`, premultiplied RGBA. Output alpha is the premultiplied-over result of FG alpha and background alpha (opaque sources stay opaque; transparent sources stay transparent where both FG and BG are transparent).

## Caps, approximations, and fuel

- **Control subset**: the vendor documents 78 controls in 12 groups including Resampling Quality menus, Corner Pin, full host setup wizards, FG Color Correction, BG Glow, BG Halftone and per-host workflows. This clean-room remake implements the core framing pipeline (Foreground Setup/Transforms/Effects, Background Setup/Transforms/Effects as listed in the manifest) and intentionally omits Resampling Quality variants, FG Sharpen, FG Color Correction, BG Sharpen, BG Glow, BG Halftone and host-only setup items; they are neither faked nor silently mapped.
- **Same-dimension model**: NinoCut output is `dimensions: same`. Reframer therefore recomposes within the existing frame: the foreground is the cropped/rotated/transformed clip and the background is a generated fill. It does not change the composition's pixel dimensions (use a custom-output upscaler if the frame itself must grow).
- **Resampling**: bilinear (`input_*` filter 1) with clamp wrapping, not Catmull-Rom/Mitchell/Sinc; repeated upscaling above 200 % will look softer than vendor "Magic Sharp" resampling.
- **Background mapping**: the Scale/Stretch/Mirror coordinate mappings, the Stretch mapping of the cropped rectangle to the full frame, and the Mirror triangle-fold tiling are clean-room interpretations of the documented Source Options. Scale mode is the documented workflow where BG Scale Master zooms the background.
- **Blur kernels**: both BG Blur and FG Blur are single 5-tap cross blurs (center 0.36, neighbours 0.16) instead of a wide quality Gaussian; diagonal softness is slightly lower than axial softness.
- **Drop shadow**: fixed offset `(1.5%, 2.0%) * min(W,H)` px, solid black, alpha derived from the single offset source sample with feather `max(FG Blend Edges, 25 %)`; not a blurred shadow pass.
- **Order of transforms**: Interpret Source rotates the cropped content; pre-position and post-position offsets are summed on the FG center, pre/post scales multiply, and post rotation happens about the FG center. This simplified order stands in for the vendor's separate pre/post transform stages.
- **GPU Rendering**: compatibility enum only; every option uses the same deterministic f32 RGBA8 path.
- **Fuel**: 1 rgba32f pass + final shader. Pass `rf_bg`: 4 bilinear reads (RGBA) + math. Final shader: background 4 pass reads at BG Blur = 0 or 20 pass reads for the 5-tap cross; FG 4 bilinear reads + optional 16 neighbour reads when FG Blur > 0; drop shadow 1 bilinear alpha read when enabled; neutral defaults early-out in the final shader (the `rf_bg` pass still runs its 4 bilinear background reads). No loops; bounded constant work per pixel.
