# KaleidoDiamonds

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 KaleidoDiamonds** effect (catalog id fx-sapphire-kaleidodiamonds; plug-in id com.themikudev.mainfx.sapphire_kaleidodiamonds; Sapphire Stylize / Kaleidoscopes category). Only public research documentation was used; no Sapphire source code was copied. Every formula, unit or constant not stated in the docs is a clean-room choice listed below.

## Behavior

KaleidoDiamonds reflects the source into a pattern of diamonds. Inside parameters (Inside Shift, Inside Z Dist, Inside Rotate) modify the source image before reflection. Center and Z Dist transform the complete result, including the reflected pattern, while Rotate changes only the reflecting mirrors.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): current layer, the documented Source clip.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input. Because omitted optional inputs sample as zero in DSL v3, mask cross-fade is gated by **use_mask** (default false). When on, white areas use the warped result and black areas keep the source clip. Sampled 1:1 at source pixel coordinates.
- **Output**: rgba8, same dimensions as the source, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height); angles are radians unless noted.

1. **Complete-result transform.** Pattern center cx = (width-1)/2 + center.x*width, cy = (height-1)/2 + center.y*width (center is a normalized offset from frame center; y also uses frame width for isotropic units). Sample-space offset q = ((x-cx)*ZDist, (y-cy)*ZDist): larger Z Dist samples farther from center, shrinking the pattern (zoom out).
2. **Mirror rotation.** Positive Rotate is clockwise on screen; the inverse mapping rotates q by -Rotate: mx = qx*cos(Rotate)+qy*sin(Rotate), my = -qx*sin(Rotate)+qy*cos(Rotate). Rotate affects only the mirror axes, so the source's Inside orientation is independent of it.
3. **Diamond lattice fold.** Rotate mirror space by 45 degrees: u = (mx+my)/sqrt(2), v = (mx-my)/sqrt(2). With tile T = 0.30*min(width,height), fold each axis by the mirrored triangle wave fold(q,T) = T*(0.5 - |mod(q/T + 0.5, 2) - 1|), which is periodic with period T, maps cell centers k*T to 0, and mirrors at extrema +/-T/2. The folded pair (fu,fv) is rotated back: ox = (fu+fv)/sqrt(2), oy = (fu-fv)/sqrt(2). In mirror space each cell is a square; rotated back to the frame it is a diamond, so the frame is filled with mirrored diamond tiles.
4. **Inside transform.** Scale the folded offset by Inside Z Dist (larger samples a wider source region, zooming the source out inside the mirrors), rotate by -Inside Rotate (positive = clockwise), then subtract Inside Shift*width from the source frame center (sx,sy) = ((width-1)/2, (height-1)/2): tx = sx + irx - shift.x*width, ty = sy + iry - shift.y*width. Positive Inside Shift moves the source image right/down inside the kaleidoscope. The source region seen in each diamond is itself diamond-shaped around the source center when Inside Rotate is 0.
5. **Kaleido Amount.** The sampled coordinate is mix((x,y), (tx,ty), clamp(Kaleido Amount, 0, 1)), so 0 returns the untouched source, 1 is the full diamond pattern, and fractional values glide continuously between them; values above 1 saturate.
6. **Wrap and sample.** Wrap X/Y independently: No leaves the coordinate unchanged (out-of-range pixels sample transparent black); Tile uses mod(q, size); Reflect mirrors around [0, size-1]. The resulting coordinate is sampled once with nearest filtering (filter 0), clamp wrap and component clamp 0..1.

The mapped source coordinate is then blended with the original pixel by **Kaleido Amount** (0 = identity, 1 = full mapping), wrapped per axis, and sampled once. The optional matte then cross-fades original channels and mapped channels. All Opaque forces output alpha 1; Normal and As Premult both preserve the working premultiplied RGBA8 values.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | vec2 | Pattern center as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| z_dist | float | 2 | 0.001..64 | Scales distance of the entire result from Center. Increase to zoom out (pattern shrinks), decrease to zoom in; default 2. Docs range 0.001 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the kaleidoscope pattern about Center by this many degrees (positive = clockwise on screen). Docs range any; clean-room cap +/-3600. |
| inside_shift | vec2 | [0,0] | vec2 | Translates the source image inside the kaleidoscope before reflection, as a normalized offset in frame-width units (positive moves the image right/down). Docs default [0 0], range any; clean-room practical cap +/-8 frame widths. |
| inside_z_dist | float | 1 | 0.001..64 | Zooms the source image inside the kaleidoscope before reflection: larger values sample a wider source area so the source shrinks (zoom out) inside the mirrors. Default 1; docs range 0.001 or greater; clean-room cap 64. |
| inside_rotate | float | 0 | -3600..3600 | Rotates the source image inside the kaleidoscope before reflection (positive = clockwise). Default 0; docs range any; clean-room cap +/-3600. |
| kaleido_amount | float | 1 | 0..4 | Overall distortion amount: 0 leaves the source unchanged, 1 gives the normal kaleidoscope. Clean-room implementation interpolates the source coordinate from identity to the kaleidoscope mapping and saturates above 1. Docs range 0 or greater; UI cap 4. |
| wrap_x | enum | Reflect | No, Tile, Reflect | Horizontal out-of-bounds handling for source sampling: No = transparent black outside source bounds; Tile = repeat source copy; Reflect = mirror source at the edges. Docs default [Reflect Reflect]. |
| wrap_y | enum | Reflect | No, Tile, Reflect | Vertical out-of-bounds handling for source sampling: No = transparent black; Tile = repeat; Reflect = mirror. Docs default [Reflect Reflect]. |
| filter | bool | true | bool | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (filter 0) to keep HD fuel viable; enable external prefiltering if smoother edges are needed. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1 and treats the source as opaque; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample warp). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. For lattice kaleidoscopes white areas use the warped result and black areas keep the source; for Polar/Radial the mask scales warp amplitude. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of stored matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0.05, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | bool | Inverts the matte (1 - mask) so the effect weight is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_diamonds**: Documented Sapphire 2027 defaults: diamond mirror lattice at Z Dist 2, Reflect/Reflect wrap, Normal opacity.
- **spinning_gem**: Rotated diamond mirrors (Rotate 22.5) with larger Z Dist 2.4, Inside Z Dist 1.25, Inside Rotate -15 and Tile/Tile wrap.
- **offset_prism**: Off-center gem shifted by Center [0.12,-0.08] with Z Dist 1.4, Rotate -30, Inside Shift [0.15,-0.1], Inside Z Dist 0.8 and Inside Rotate 30.
- **diamond_lattice**: Dense 45-degree diamond field: Z Dist 4, Rotate 45, Inside Z Dist 1.5 and Reflect/Reflect wrap.
- **soft_morph**: Half-strength distortion (Kaleido Amount 0.45) with Rotate 10, gliding from the untouched source toward the diamond pattern.
- **void_edges**: Diameter-filling crystal with tight Z Dist 1.2, Rotate 15, Inside Z Dist 1.8 and No/No wrap for transparent-black borders.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), in a single shader with no passes or buffers. The documented **Filter** toggle is accepted for parity but is a no-op in this build; prefilter the plate externally if smoother edges are needed.
- **Early-outs**: when Kaleido Amount is 0 or the active matte weight is 0, the shader skips all mapping and source resampling and leaves the original pixel untouched (except All Opaque forcing alpha 1).
- **Bounded matte taps**: the optional matte is sampled only when use_mask is true. With blur_mask sigma = blur_mask * 0.5 * min(width, height) below 0.001 it uses one nearest tap; otherwise a fixed 5-tap cross (center plus +/-sigma on X and Y, weights 1 and exp(-0.5)); at most 5 spatial matte taps per pixel (15 channel reads in Luma mode). This is an approximation of the documented Gaussian matte blur, not a full separable or pixel-exact Gaussian.
- **Amount**: Kaleido Amount is clamped to 0..1 internally; values above 1 saturate to the normal kaleidoscope mapping. The documented range is 0 or greater; the UI exposes 0..4 for authoring safety.
- **Ranges**: rotations and rotations inside are capped +/-3600 degrees; Z Dist and Inside Z Dist are clamped 0.001..64; Center and Inside Shift are normalized offsets with practical cap +/-8 frame widths. Wrap No returns transparent black outside the source.
- **Geometry is a clean-room reconstruction**: Sapphire does not document its lattice folding, tile size, radial ring spacing or wrap reflection details. This build uses a 45-degree rotated square lattice of tile size 0.30*min(W,H) in mirror space.
- **Opacity**: Normal and As Premult coincide because the single nearest sample and channel cross-fade operate directly on premultiplied RGBA8 data; All Opaque sets alpha 1.
- **Not implemented**: shared Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, Load/Save Preset UI, on-screen widgets and the Crop Input parameters. Shared Mocha controls are replaced by the optional gated matte.
- **Fuel**: default path (use_mask off) performs one source tap (four channels), a handful of trig/fold operations and constant-size branches per pixel. Mask enabled adds at most 5 nearest matte spatial taps. No loops over image dimensions, so fuel stays linear in pixel count and viable at HD.
