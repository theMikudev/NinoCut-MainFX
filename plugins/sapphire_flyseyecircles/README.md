# FlysEyeCircles

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 FlysEyeCircles** effect (plug-in id com.themikudev.mainfx.sapphire_flyseyecircles; Sapphire Kaleidoscopes category, S_FlysEyeCircles). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

FlysEyeCircles splits the image into circular tiles and transforms the image inside each one to produce a fly's-eye effect. Overlap options control how circles combine where they intersect. The Inside parameters alter the Source image before tiling, while the Tile parameters transform the full fly's-eye pattern.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, the matte path is gated by **use_mask** (default false). When on, white areas use the effect result and black areas keep the source clip (cross-fade at the output pixel). Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

1. **Circle lattice.** Horizontal center spacing sx = max(W,1)/TileFrequency, vertical spacing sy = sx*TileRelHeight. Circle centers are ((i+0.5)*sx + shift.x*W, (j+0.5)*sy + shift.y*W). Base radius r0 = 0.75*max(sx, sy) and circle radius r = r0*CircleRadius; r0 exceeds the rectangular-lattice covering radius sqrt((sx/2)^2+(sy/2)^2) when Tile Rel Height is moderate, so Circle Radius 1 overlaps neighbors and covers the frame, while smaller values open gaps between circles.
2. **Coverage weights.** For every pixel a constant 3x3 neighborhood of circle centers is inspected (no source sampling in this loop). Each circle weight w = 1 when distance d <= r*(1-EdgeSoftness), fades via smoothstep(r, r*(1-EdgeSoftness), d) up to d = r, and is 0 beyond r. Edge Softness 0 gives a crisp binary circle.
3. **Mapped coordinate per circle.** For each circle center c, anchor a = F + (c - F)*OverallZdist (F = frame center). At Overall Zdist 1 anchors equal centers (neutral); at 0 every tile is anchored at F so all tiles contain identical images; >1 zooms out and <1 zooms in. Local offset l = (x,y) - c is scaled by Inside Zdist and rotated by -Inside Rotate (positive = clockwise): s_i = a + R(-InsideRotate)*(l*InsideZdist).
4. **Combine modes (single-tap approximation).** Ave: coverage = clamp(sum w_i, 0, 1), coordinate = sum(w_i*s_i)/sum(w_i). Screen: coverage = 1 - prod(1 - w_i), same weighted coordinate. Max: strongest w_i and its s_i. Min: weakest nonzero w_i and its s_i. Mult: coverage = product of nonzero w_i, same weighted coordinate. When no circle contributes the pixel takes the empty-space color: transparent black (0,0,0,0) for Ave, black (0,0,0,1) for Screen/Max, white (1,1,1,1) for Min/Mult.
5. **Wrap, sampling, mask.** Wrap applies to the single combined coordinate (No = transparent black outside, Tile = repeat, Reflect = mirror); the sampled RGBA is mixed from the empty color (coverage 0) to the sample (coverage 1) and then cross-faded with the original source pixel by the active matte weight. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tile_frequency | float | 12 | 0.1..64 | Frequency of the tile pattern across the frame; increase for more, smaller tiles. Docs default 12, range 0.1 or greater; clean-room cap 64. |
| tile_rel_height | float | 1 | 0.01..16 | Relative height of the tile cells/shapes; increase for taller tiles. Docs default 1, range 0.01 or greater; clean-room cap 16. |
| tile_shift | vec2 | [0,0] | vec2 | Translates the tile pattern as a normalized offset in frame-width units ([0,0] = no shift; positive moves the pattern right/down; y also uses frame width for isotropic units). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| circle_overlap | enum | Ave | Ave, Screen, Max, Min, Mult | How overlapping circles combine. Clean-room single-tap approximation (one source sample per pixel): Ave averages mapped coordinates weighted by coverage and clamps summed coverage; Screen uses coverage 1-prod(1-w); Max picks the strongest circle; Min picks the weakest contributing circle; Mult multiplies contributing weights. Empty gaps are transparent black for Ave, black for Screen/Max and white for Min/Mult. Docs default Ave. |
| circle_radius | float | 1 | 0..1 | Radius of the circles relative to each other (0..1; default 1). Base radius = 0.75*max(cell width, cell height), so radius 1 overlaps neighbors and covers the frame; values below 1 leave empty spaces between the circles whose color depends on Circle Overlap. Docs range 0 to 1. |
| edge_softness | float | 0 | 0..1 | Softness of circle edges (0..1; default 0 = crisp edge). Each circle coverage fades from 1 at radius*(1-edge_softness) to 0 at radius. Increasing it may reveal the 3x3 tile-search window as rectangular artifacts at large radii, so lower Circle Radius as the docs suggest. Docs range 0 to 1. |
| inside_zdist | float | 2 | 0..64 | Zoom factor of the image inside each tile: values greater than 1 zoom out (sample a wider source area), values less than 1 zoom in. With Inside Rotate 0 and Overall Zdist 1, value 1 reproduces the source. Docs default 2, range 0 or greater; clean-room cap 64 (0 collapses to the tile anchor). |
| inside_rotate | float | 0 | -3600..3600 | Rotation angle of the source image inside each tile, in degrees (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| overall_zdist | float | 1 | -64..64 | Creates an overall zooming effect by making each tile look toward (decrease, zoom in) or away from (increase, zoom out) the frame center: tile source anchor = frame center + (tile center - frame center) * Overall Zdist. 0 makes all tiles contain identical images around the frame center; 1 is neutral. Docs default 1, range any; clean-room cap +/-64. |
| wrap | enum | Reflect | No, Tile, Reflect | Out-of-bounds source access when a tile samples outside the source: No = transparent black beyond the borders; Tile = repeats a copy of the image; Reflect = repeats a mirrored copy. Docs default Reflect (TileScramble docs default No). |
| filter | bool | true | bool | Documented averaging-resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte/mask input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. White areas use the Mask effect result and black areas keep the source clip. |
| mask_use | enum | Luma | Luma, Alpha | How the matte/mask becomes a monochrome weight: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte/mask before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0.05, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte/mask (1 - weight) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_circles**: Documented Sapphire 2027 defaults: 12 tiles across, Circle Overlap Ave, Circle Radius 1, Edge Softness 0, Inside Zdist 2, Overall Zdist 1, Reflect wrap.
- **soft_lenses**: Slightly smaller circles with soft edges and a gentle inside rotation.
- **screen_pebbles**: Screen combination with separated soft circles on taller cells.
- **dark_minimum**: Min overlap mode picks the weakest contributing circle; gaps become white.
- **multiply_tiles**: Mult multiplies overlapping weights with white gaps; uses Tile wrap and inward zoom.
- **offset_zoom**: Shifted lattice of full-size circles with an outward overall zoom and rotated inside image.

## Caps, approximations and fuel

- **Single-tap overlap approximation**: overlap modes are evaluated on per-circle coverage weights and mapped coordinates, then exactly one nearest source sample is taken at the combined coordinate (or at the strongest/weakest circle for Max/Min). True multi-sample Screen/Max/Min/Mult blending of differently mapped circle images is not performed; this keeps one source tap per pixel.
- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted but a no-op.
- **Early-outs**: when Inside Zdist = 1, Overall Zdist = 1 and Inside Rotate is a multiple of 360 degrees with Circle Radius 1 and Edge Softness 0 (guaranteed full coverage, neutral combine), or when the active matte weight is 0, all circle work is skipped and the source is left untouched (except All Opaque forcing alpha 1). Only the fixed 3x3 neighborhood is evaluated; if soft circles or very tall cells extend beyond it, artifacts can appear at the search-window border as the docs warn.
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true; blur_mask below 0.001 sigma uses one nearest tap, otherwise a fixed 5-tap cross (weights 1 and exp(-0.5)), at most 5 matte taps per pixel.
- **Geometry and modes are clean-room choices**: circle lattice spacing, r0 = 0.75*max(sx,sy), soft-edge smoothstep, the empty-space colors, and the single-tap combine formulas are reconstructions from the documented descriptions; Sapphire does not document its overlap equations.
- **Ranges**: Tile Frequency 0.1..64, Tile Rel Height 0.01..16, Tile Shift +/-8 frame widths, Circle Radius 0..1, Edge Softness 0..1, Inside Zdist 0..64, Inside Rotate +/-3600 degrees, Overall Zdist +/-64.
- **Not implemented**: shared Mocha tracking/masks, motion blur, OCIO, pixel-aspect overrides, preset UI, on-screen Tile Freq/Tile Shift widgets and Crop Input parameters.
- **Fuel**: one source tap (four channels), a fixed 3x3 loop (9 iterations of distance + coordinate math, no sampling inside the loop) and constant-size branches per pixel; mask enabled adds at most 5 nearest matte taps. No loops over tile counts, so fuel stays linear in pixel count and viable at HD.
