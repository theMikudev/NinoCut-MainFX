# TileScramble

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 TileScramble** effect (plug-in id com.themikudev.mainfx.sapphire_tilescramble; Sapphire Kaleidoscopes category, S_TileScramble). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

TileScramble breaks the image into rectangular tiles and shifts the picture within each tile, like a wall of small mirrors reflecting the source image, each aimed in a random direction. The shift amount and direction are controllable; zero Scramble Speed gives the original image. The optional Matte scales the warping amplitude by its gray values rather than cross-fading with the source.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Matte input. Because omitted optional inputs sample as zero in DSL v3, the matte path is gated by **use_mask** (default false). When on, gray values scale the warp amplitude by interpolating the mapped coordinate from the original pixel; black leaves pixels untouched. Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

1. **Tile grid.** Base cell width cw0 = max(W,1)/round(Tiles); tile width cw = cw0*TileRelWidth and tile height ch = cw0*TileRelHeight. Tile Shift subtracts (shift.x*W, shift.y*W) before cell lookup and adds it back to the tile center: cell index (i,j) = floor(((x,y) - shiftPx)/(cw,ch)), tile center c = ((i+0.5)*cw+shx, (j+0.5)*ch+shy). Shifting the grid moves only the tile boundaries; the picture warping is computed relative to the output pixel, so at Z Dist 1 and Scramble Speed 0 the source is unchanged for any Tile Shift.
2. **Per-tile random direction.** Seed s = clamp(Seed, 0, 1000). Two independent deterministic hashes give rx = 2*hash2(i*1.31 + s*7.13 + 3.7, j*1.73 + s*3.91 + 11.3) - 1 and ry = 2*hash2(i*2.11 + s*5.37 + 19.1, j*1.19 + s*9.07 + 31.7) - 1, each in [-1,1], so equal seeds and tile indices repeat identically.
3. **Scramble shift and Z Dist.** The per-tile scramble offset is (rx*ScrambleRelX, ry*ScrambleRelY)*ScrambleSpeed*cw0. Z Dist scales the distance from the tile center: warp offset = ((x,y) - c)*(ZDist - 1) + scramble offset. At Z Dist 1 the zoom term vanishes; Z Dist > 1 zooms the tile picture out, < 1 zooms in.
4. **Rotate Warp Dir.** The warp offset is rotated by -RotateWarpDir (positive = clockwise on screen): rotated = (dx*cos(a) + dy*sin(a), -dx*sin(a) + dy*cos(a)).
5. **Matte amplitude and coordinate.** With use_mask off the weight is 1. With it on, the active matte weight w (Luma or Alpha, optional invert/blur) interpolates the source coordinate from the untouched pixel to the scrambled coordinate: final = (x,y) + rotated*warpOffset*w. A black matte therefore leaves pixels untouched, and gray values scale the warping amplitude continuously. Scramble Speed 0 with Z Dist 1 (or weight 0) is an early-out returning the source.
6. **Wrap, sample, opacity.** Wrap No leaves the final coordinate unchanged (out-of-range samples transparent black); Tile repeats the source with period (W,H); Reflect mirrors at the edges. The coordinate is sampled once with nearest filtering (filter 0) and channels are clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| scramble_speed | float | 0.1 | -8..8 | How much scrambling to apply to each tile: each tile shifts its picture by a random direction vector scaled by Scramble Speed, one tile width and Scramble Rel X/Y. Zero gives the original image. Docs default 0.1, range any; clean-room cap +/-8 (negative reverses the shift). |
| scramble_rel_x | float | 1 | 0..8 | Relative scramble amount in X. Set to zero to get only vertical scrambling. Docs default 1, range 0 or greater; clean-room cap 8. |
| scramble_rel_y | float | 1 | 0..8 | Relative scramble amount in Y. Set to zero to get only horizontal scrambling. Docs default 1, range 0 or greater; clean-room cap 8. |
| tiles | float | 10 | 1..256 | How many tiles across the image. Increase for many tiny tiles; decrease for a few large ones. Docs default 10, range 1 or greater; clean-room cap 256 (rounded to an integer). |
| tile_rel_width | float | 1 | 0.01..16 | Scales the width of each tile relative to the base cell width width/Tiles. Docs default 1, range 0.01 or greater; clean-room cap 16. (The research table swaps the width/height wording; this build scales the named axis.) |
| tile_rel_height | float | 1 | 0.01..16 | Scales the height of each tile relative to the base cell width width/Tiles. Docs default 1, range 0.01 or greater; clean-room cap 16. (The research table swaps the width/height wording; this build scales the named axis.) |
| tile_shift | vec2 | [0,0] | vec2 | Shifts the edges of the tiles in X and Y as a normalized offset in frame-width units (y also uses frame width); the picture inside is not shifted by this control. Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| rotate_warp_dir | float | 0 | -3600..3600 | Rotates the warping direction by this many degrees (positive = clockwise on screen); animate to rotate each tile's shifted picture around its center. Docs default 0, range any; clean-room cap +/-3600. |
| z_dist | float | 1 | 0.01..64 | Scales the distance of the image in each tile in or out from its center: increase to zoom out, decrease to zoom in. Docs default 1, range 0.01 or greater; clean-room cap 64. |
| seed | float | 0.123 | 0..1000 | Initializes the deterministic per-tile random generator. Different seeds give different shifts; the same seed and tile index always repeat identically. Docs default 0.123, range 0 or greater; clean-room cap 1000. |
| wrap | enum | No | No, Tile, Reflect | Out-of-bounds source access for shifted tile samples: No = transparent black beyond the borders; Tile = repeats a copy of the image; Reflect = repeats a mirrored copy. Docs default No. |
| filter | bool | false | bool | Documented averaging-resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. Docs default off; this build always uses one nearest tap. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte/mask input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. Gray values internally scale the warping amplitude (coordinate interpolation) rather than cross-fading with the source. |
| mask_use | enum | Luma | Luma, Alpha | How the matte/mask becomes a monochrome weight: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0 | 0..8 | Softens the matte/mask before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte/mask (1 - weight) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_scramble**: Documented Sapphire 2027 defaults: Scramble Speed 0.1, Tiles 10, Z Dist 1, Seed 0.123, Wrap No, Normal opacity.
- **horizontal_shear**: Stronger shift using only the random X component (Scramble Rel Y 0) across 12 tiles.
- **vertical_shear**: Only vertical scrambling with taller tiles.
- **rotated_mirrors**: Warp direction rotated 35 degrees with a slight zoom-out and 9 tiles.
- **tile_zoom_wrap**: Gentle scramble with Z Dist 1.4 (zoom out per tile) and Tile wrap keeping every tile filled.
- **reflected_shift**: Large anisotropic shift with shifted tile boundaries, rotated warp direction and Reflect wrap.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op; prefilter externally when Z Dist > 1 produces aliasing.
- **Early-outs**: when Scramble Speed is 0 and Z Dist is 1, or when the active matte weight is 0, the shader skips tile lookup, hashing, wrap and source resampling and leaves the original pixel untouched (except All Opaque forcing alpha 1).
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true; blur_mask sigma below 0.001 (default 0) uses one nearest tap, otherwise a fixed 5-tap cross (weights 1 and exp(-0.5)), at most 5 matte taps per pixel. Approximation of Gaussian Blur Matte.
- **Random generator and warp formula are clean-room choices**: Sapphire does not document its RNG or per-tile shift equations. This build uses two hash2 calls per tile, scramble magnitude scaled by one base cell width (cw0), an isotropic frame-width unit for Tile Shift Y, and a zoom term (pixel - tile center)*(Z Dist - 1) that is exactly neutral at Z Dist 1. The research table swaps the Tile Rel Width/Height descriptions; this build scales the axis named by each parameter.
- **Ranges**: Scramble Speed clamped -8..8; Scramble Rel X/Y 0..8; Tiles rounded and clamped 1..256; Tile Rel Width/Height 0.01..16; Tile Shift +/-8 frame widths; Rotate Warp Dir +/-3600 degrees; Z Dist 0.01..64; Seed 0..1000.
- **Opacity**: Normal and As Premult coincide on premultiplied RGBA8; All Opaque forces alpha 1. With Wrap No, shifted-in samples from outside the source are transparent black, so Normal preserves the cutout edges.
- **Not implemented**: shared Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI and Crop Input parameters.
- **Fuel**: default path does one source tap (four channels), two hash2 calls, a few arithmetic/trig operations and constant-size branches per pixel; mask enabled adds at most 5 nearest matte taps. No loops over tile counts, so fuel stays linear in pixel count and viable at HD.
