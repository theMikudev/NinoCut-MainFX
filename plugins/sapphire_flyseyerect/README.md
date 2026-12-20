# FlysEyeRect

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 FlysEyeRect** effect (plug-in id com.themikudev.mainfx.sapphire_flyseyerect; Sapphire Kaleidoscopes category, S_FlysEyeRect). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

FlysEyeRect splits the image into rectangular tiles and transforms the image inside each one to create a fly's-eye effect. The Inside parameters modify the Source image before it is tiled, and the Tile parameters transform the whole fly's-eye pattern.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, the matte path is gated by **use_mask** (default false). When on, white areas use the effect result and black areas keep the source clip (cross-fade at the output pixel). Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

1. **Tile grid.** Tile cell width cw = max(W,1)/TileFrequency and height ch = cw*TileRelHeight. Tile Shift subtracts (shift.x*W, shift.y*W) before cell lookup, then is added back to tile centers, so it translates the whole pattern. Cell index i = floor((x-shx)/cw), j = floor((y-shy)/ch); tile center c = ((i+0.5)*cw+shx, (j+0.5)*ch+shy).
2. **Overall Zdist.** Frame center F = ((W-1)/2, (H-1)/2). Tile source anchor a = F + (c - F)*OverallZdist. At 1 each tile is anchored at its own center (neutral); at 0 all tiles are anchored at F and therefore contain identical images; >1 makes tiles look away from the center (zoom out) and <1 toward it (zoom in).
3. **Inside transform.** Local offset l = (x,y) - c is multiplied by Inside Zdist (larger samples a wider source area, zooming the image out inside the tile) and rotated by -Inside Rotate (positive = clockwise): s = a + R(-InsideRotate)*(l*InsideZdist). When Overall Zdist is 1, Inside Zdist is 1 and Inside Rotate is 0, s = (x,y) and the result equals the input image as documented.
4. **Wrap and sample.** Wrap No leaves s unchanged (out-of-range samples transparent black); Tile repeats the source with period (W,H); Reflect mirrors across the edges. The mapped coordinate is sampled once with nearest filtering (filter 0), component-clamped 0..1.
5. **Mask and opacity.** With use_mask on the active matte weight cross-fades the mapped result (white) with the original source pixel (black). All Opaque forces output alpha 1; Normal and As Premult both operate on stored premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tile_frequency | float | 12 | 0.1..64 | Frequency of the tile pattern across the frame; increase for more, smaller tiles. Docs default 12, range 0.1 or greater; clean-room cap 64. |
| tile_rel_height | float | 1 | 0.01..16 | Relative height of the tile cells/shapes; increase for taller tiles. Docs default 1, range 0.01 or greater; clean-room cap 16. |
| tile_shift | vec2 | [0,0] | vec2 | Translates the tile pattern as a normalized offset in frame-width units ([0,0] = no shift; positive moves the pattern right/down; y also uses frame width for isotropic units). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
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

- **default_rect**: Documented Sapphire 2027 defaults: 12 tiles across, square cells, Inside Zdist 2, Overall Zdist 1, Reflect wrap, Normal opacity.
- **wide_grid**: Wide rectangular cells with a slight inside rotation.
- **tall_windows**: Tall narrow window tiles looking slightly outward from the frame center.
- **atlas_rotate**: Large rotated cells with a diagonal pattern shift.
- **identical_centers**: Overall Zdist 0 makes every tile show the same source region around the frame center, with Tile wrap.
- **isolated_no_wrap**: No wrap leaves transparent-black borders inside each tile when the mapped source falls outside the frame.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted but is a no-op; prefilter externally if smoother edges are needed.
- **Early-outs**: when Inside Zdist = 1, Overall Zdist = 1 and Inside Rotate is a multiple of 360 degrees, or when the active matte weight is 0, all grid and sampling work is skipped and the source is left untouched (except All Opaque forcing alpha 1).
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true; blur_mask below 0.001 sigma uses one nearest tap, otherwise a fixed 5-tap cross (weights 1 and exp(-0.5)), at most 5 matte taps per pixel. Approximation of Gaussian Blur Mask.
- **Ranges**: Tile Frequency 0.1..64, Tile Rel Height 0.01..16, Tile Shift +/-8 frame widths, Inside Zdist 0..64, Inside Rotate +/-3600 degrees, Overall Zdist +/-64 (negative values mirror anchors across the frame center).
- **Geometry is a clean-room reconstruction**: Sapphire does not document cell layout, anchor construction or the exact overall-zoom law; the planar anchor interpolation F + (c-F)*OverallZdist and the isotropic frame-width unit for the Y shift are clean-room choices.
- **Opacity**: Normal and As Premult coincide because the single nearest sample and channel cross-fade operate directly on premultiplied RGBA8; All Opaque forces alpha 1.
- **Not implemented**: shared Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI, on-screen Tile Freq/Tile Shift widgets and Crop Input parameters.
- **Fuel**: default path does one source tap (four channels), a few arithmetic/trig operations and constant-size branches per pixel; mask enabled adds at most 5 nearest matte taps. No loops over tile counts, so fuel stays linear in pixel count and viable at HD.
