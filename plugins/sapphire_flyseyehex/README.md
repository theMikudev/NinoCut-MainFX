# FlysEyeHex

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 FlysEyeHex** effect (plug-in id com.themikudev.mainfx.sapphire_flyseyehex; Sapphire Kaleidoscopes category, S_FlysEyeHex). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

FlysEyeHex splits the image into hexagonal tiles and transforms the image within each tile for a fly's-eye effect. Raising Edge Softness creates a smoother blend where tiles meet. The Inside parameters modify the Source image before tiling, whereas the Tile parameters transform the complete fly's-eye pattern.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, the matte path is gated by **use_mask** (default false). When on, white areas use the effect result and black areas keep the source clip (cross-fade at the output pixel). Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

1. **Hex grid.** Horizontal center spacing sx = max(W,1)/TileFrequency; vertical row spacing sy = sx*(sqrt(3)/2)*TileRelHeight. Pointy-top hexagonal centers sit at ((k + 0.5 + 0.5*(r mod 2))*sx, (r + 0.5)*sy) for alternating rows r. Tile Shift subtracts (shift.x*W, shift.y*W) before lookup; Tile Rotate rotates the pattern about the frame center F (inverse rotation in pattern space, positive = clockwise on screen).
2. **Cell lookup.** The nearest hexagon center to the pattern-space point is found by a constant 3x3 search over candidate rows and columns (nearest-center Voronoi of the hex lattice); the winning center is transformed back to screen space as c.
3. **Overall Zdist.** Tile source anchor a = F + (c - F)*OverallZdist. At 1 each tile is anchored at its own center (neutral); at 0 all tiles are anchored at F and contain identical images; >1 looks away from the center (zoom out) and <1 toward it (zoom in).
4. **Inside transform and identity.** Local offset l = (x,y) - c is scaled by Inside Zdist and rotated by -Inside Rotate (positive = clockwise): s_tile = a + R(-InsideRotate)*(l*InsideZdist). When Overall Zdist, Inside Zdist and Tile Rotate are identity and Inside Rotate is 0, the mapped coordinate equals the output pixel coordinate and the frame is left unchanged.
5. **Edge Softness.** With softness s in 0..1, hexagonal distance to the cell edge is computed in grid space (anisotropic y is un-scaled by Tile Rel Height). edge_factor = 1 when s = 0, otherwise smoothstep(0, s*0.5*sx, distance_to_edge). The final coordinate is mix((x,y), s_tile, edge_factor): crisp tiles everywhere at 0, smoothly fading tile mapping toward the untouched source pixel at cell borders as softness rises.
6. **Wrap, mask and opacity.** Wrap No/Tile/Reflect maps the final coordinate per axis and No yields transparent black outside the source; one nearest source sample is taken. With use_mask on the matte weight cross-fades the tile result with the original source pixel. All Opaque forces alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tile_frequency | float | 12 | 0.1..64 | Frequency of the tile pattern across the frame; increase for more, smaller tiles. Docs default 12, range 0.1 or greater; clean-room cap 64. |
| tile_rel_height | float | 1 | 0.01..16 | Relative height of the tile cells/shapes; increase for taller tiles. Docs default 1, range 0.01 or greater; clean-room cap 16. |
| tile_shift | vec2 | [0,0] | vec2 | Translates the tile pattern as a normalized offset in frame-width units ([0,0] = no shift; positive moves the pattern right/down; y also uses frame width for isotropic units). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| tile_rotate | float | 0 | -3600..3600 | Rotation angle of the tile pattern about the frame center, in degrees (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| edge_softness | float | 0 | 0..1 | Softness of the edges between the hexagonal tile shapes (0..1; default 0 = crisp cell boundaries). Clean-room single-tap approximation: near a tile edge the mapped coordinate fades toward the original pixel across a band of edge_softness*0.5 cell widths. Docs range 0 to 1. |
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

- **default_hex**: Documented Sapphire 2027 defaults: 12 tiles across, Hex Tile Rel Height 1, Tile Rotate 0, Edge Softness 0, Inside Zdist 2, Overall Zdist 1, Reflect wrap.
- **soft_honeycomb**: Soft tile edges with a gentle inside rotation.
- **tall_cells**: Taller hexagonal cells with more of them across and a slight outward zoom.
- **rotated_swarm**: Tile pattern rotated 30 degrees with shifted origin and soft edges.
- **mirror_center**: Overall Zdist 0 repeats the same center crop in every hexagon, with Tile wrap.
- **no_wrap_prism**: No wrap isolates each hexagon on transparent black with a stronger outward zoom and rotation.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted but is a no-op.
- **Early-outs**: when Inside Zdist = 1, Overall Zdist = 1 and Inside Rotate is a multiple of 360 degrees, or when the active matte weight is 0, the grid search and source resampling are skipped and the source is left untouched (except All Opaque forcing alpha 1).
- **Edge Softness is a single-tap approximation**: instead of sampling and blending multiple neighboring hexagonal tiles, the mapped coordinate fades toward the original output pixel within a band of edge_softness*0.5*sx around each hexagon border, so softened edges still cost exactly one source tap.
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true; blur_mask below 0.001 sigma uses one nearest tap, otherwise a fixed 5-tap cross (weights 1 and exp(-0.5)), at most 5 matte taps per pixel.
- **Geometry is a clean-room reconstruction**: pointy-top hexagons with sx = W/TileFrequency and sy = sx*(sqrt(3)/2)*TileRelHeight, a 3x3 nearest-center lookup, and anchor interpolation F + (c-F)*OverallZdist are clean-room choices; Sapphire does not document its lattice or zoom law.
- **Ranges**: Tile Frequency 0.1..64, Tile Rel Height 0.01..16, Tile Shift +/-8 frame widths, Tile Rotate +/-3600 degrees, Edge Softness 0..1, Inside Zdist 0..64, Inside Rotate +/-3600 degrees, Overall Zdist +/-64.
- **Opacity**: Normal and As Premult coincide on premultiplied RGBA8; All Opaque forces alpha 1. Shared Mocha tracking/masks, motion blur, OCIO, pixel-aspect overrides, preset UI, on-screen widgets and Crop Input parameters are not implemented.
- **Fuel**: one source tap (four channels), a fixed 9-iteration nearest-center search and constant-size branches per pixel; mask enabled adds at most 5 nearest matte taps. No loops over tile counts, so fuel stays linear in pixel count and viable at HD.
