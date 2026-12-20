# WarpChroma

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpChroma** effect (plug-in id S_WarpChroma; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpChroma splits the source into spectral bands and warps each band by a different amount: red follows the From transformation, blue follows the To transformation, and intermediate colors sit between them. From and To are spatial zoom/rotate/shift transforms, not time controls. Center, Warp Amount, Brightness, Color1/2/3, White Balance, Wrap, Filter, Matte controls and Opacity complete the effect.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask/Matte input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. **Post-effect** (default) blends the spectral result over the untouched source at the output pixel by the matte; **Pre-effect** multiplies the result by a nearest matte sample at the green/midpoint warped source coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), C = ((width-1)/2, (height-1)/2).

1. **Center and transform parameters.** c = C + Center * width (isotropic frame-width offsets, clamped +/-8). With Warp Amount a = clamp(Warp Amount, 0, 8): From Z = pow(clamp(From Z Dist, 0.001, 64), a), From angle = radians(clamp(From Rotate, +/-3600)) * a, From shift = (From Shift.x * width, From Shift.y * height) * a; To uses the analogous To parameters. Midpoint uses z_mid = sqrt(Z_from * Z_to), angle_mid = 0.5*(angle_from + angle_to), shift_mid = 0.5*(shift_from + shift_to).
2. **Inverse mapping.** For output pixel p = (x, y) and px = x - cx, py = y - cy, each transformation produces a source coordinate sx = cx + (px*z)*cos(angle) + (py*z)*sin(angle) - shift.x; sy = cy - (px*z)*sin(angle) + (py*z)*cos(angle) - shift.y. Positive rotate turns the image clockwise on screen; positive shift moves it right/down; z > 1 samples farther out and zooms out.
3. **Three spectral taps.** Sample the source with nearest filtering at the From coordinate (red end), midpoint coordinate (green end) and To coordinate (blue end). Each tap is wrapped independently per axis (No: outside [-0.5, width-0.5) x [-0.5, height-0.5) is transparent black; Tile repeats; Reflect mirrors).
4. **Spectral mixing.** Clamp Color1/Color2/Color3 components 0..1. With White Balance on, normalize each color channel across the three colors so they sum to 1 (fallback 1/3 each if the sum is zero); off uses the clamped colors directly. RGB out = (Color1 * FromTap + Color2 * MidTap + Color3 * ToTap) * Brightness. Alpha weight per tap is the mean of that tap color's RGB components, applied to the tap alpha. Default colors make R follow From, G the midpoint and B To; when all taps coincide the default colors preserve the source exactly.
5. **Matte and opacity.** If use_mask is on and the output-pixel matte is 0: Post-effect keeps the untouched source; Pre-effect returns transparent black. For Post-effect, output = mix(untouched source, spectral result, matte). For Pre-effect, spectral RGB and alpha are multiplied by a nearest matte sample at the midpoint warped coordinate (mask_use and invert_mask apply; blur_mask is not applied to this coordinate lookup). All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8. The Steps parameter is accepted for parity but the shader always uses three taps.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| apply_mask | enum | Post-effect | Post-effect, Pre-effect | Where the optional matte is applied. Post-effect (default) blends the spectral result over the untouched source by the output-pixel matte; Pre-effect multiplies the spectral result by a single nearest matte sample at the green/midpoint warped source coordinate (blur_mask is not applied to that coordinate lookup). Active only when use_mask is on. Docs default Post-effect. |
| steps | int | 15 | 3..100 | Documented number of spectrum samples between From (red) and To (blue). Default 15, range 3..100. Accepted for parity but a no-op in this clean-room build: the shader always uses three nearest taps (From, midpoint, To) to stay within SDK 1.8.0 fuel. |
| center | vec2 | [0,0] | any | Center of rotation and zooming in screen coordinates relative to the frame center, in isotropic frame-width units ([0,0] = frame center). Docs default [0 0], range any; shader clamps each axis to +/-8. |
| from_z_dist | float | 0.85 | 0.001..64 | Distance/zoom of the From (red) transformation about Center. Greater than 1 samples farther out and zooms out; less than 1 zooms in. Applied as pow(From Z Dist, Warp Amount). Docs default 0.85, range 0.001 or greater; clean-room cap 64. |
| from_rotate | float | 0 | -3600..3600 | Rotation angle of the From (red) transformation in degrees about Center (positive = clockwise on screen), multiplied by Warp Amount. Docs default 0, range any; clean-room cap +/-3600. |
| from_shift | vec2 | [0,0] | any | Horizontal (frame widths) and vertical (frame heights) translation of the From (red) transformation; positive moves the image right/down. Multiplied by Warp Amount. Non-zero shift makes Center less meaningful, as documented. Docs default [0 0], range any; shader clamps each axis to +/-8. |
| to_z_dist | float | 1 | 0.001..64 | Distance/zoom of the To (blue) transformation about Center. Greater than 1 zooms out, less than 1 zooms in. Applied as pow(To Z Dist, Warp Amount). Docs default 1, range 0.001 or greater; clean-room cap 64. |
| to_rotate | float | 0 | -3600..3600 | Rotation angle of the To (blue) transformation in degrees about Center (positive = clockwise on screen), multiplied by Warp Amount. Docs default 0, range any; clean-room cap +/-3600. |
| to_shift | vec2 | [0,0] | any | Horizontal (frame widths) and vertical (frame heights) translation of the To (blue) transformation; positive moves the image right/down. Multiplied by Warp Amount. Docs default [0 0], range any; shader clamps each axis to +/-8. |
| warp_amount | float | 0.5 | 0..8 | Scales the overall From and To transforms: zoom = z^warp_amount (midpoint uses geometric mean), rotation and shift multiplied by warp_amount. 0 disables both transforms (the image is left spatially unchanged; Brightness still applies). Docs default 0.5, range 0 or greater; clean-room cap 8. |
| brightness | float | 1 | 0..8 | Scales RGB brightness of the warped result after spectral mixing. Docs default 1, range 0 or greater; clean-room cap 8. |
| color1 | vec3 | [1,0,0] | any | Spectral per-channel weight for the From tap. Default [1,0,0] makes red follow From. Components clamped 0..1. Docs default rgb [1 0 0]. |
| color2 | vec3 | [0,1,0] | any | Spectral per-channel weight for the midpoint tap. Default [0,1,0] makes green follow the midpoint between From and To. Components clamped 0..1. Docs default rgb [0 1 0]. |
| color3 | vec3 | [0,0,1] | any | Spectral per-channel weight for the To tap. Default [0,0,1] makes blue follow To. Components clamped 0..1. Docs default rgb [0 0 1]. |
| white_balance | bool | false | true / false | When enabled, the three colors are normalized per channel so they sum to white; pixels where all taps coincide then keep their original color. When off, the clamped colors are used directly as weights (the default colors already sum to white). Docs default off. |
| wrap_x | enum | No | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default for this effect: No. |
| wrap_y | enum | No | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default for this effect: No. |
| filter | bool | false | true / false | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| use_mask | bool | false | true / false | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | Luma | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | true / false | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |

## Presets

- **default_chroma**: Documented Sapphire 2027 defaults: From Z Dist 0.85, To Z Dist 1, Warp Amount 0.5, default RGB spectral colors, No/No wrap, Filter off.
- **prism_spread**: Counter-rotated, counter-shifted red and blue with stronger Warp Amount for a wide spectral split.
- **zoom_burst**: Strong chromatic zoom burst: red zooms in, blue zooms out, green sits between, with slight brightening.
- **spin_split**: Counter-rotating spectral twist with equal From/To Z Dist.
- **subtle_fringe**: Low Warp Amount lens-style chromatic fringe for dialog and titles.
- **warm_cool_spectrum**: Custom warm/mid/cool spectral colors with White Balance enabled and opposing horizontal shifts.

## Caps, approximations and fuel

- **Sampling**: three nearest source taps per pixel on the active path (From/mid/To, input_* filter 0), plus at most one untouched-source tap for the early-outs or Post-effect matte blend; no extra spatial samples. **Filter** is accepted for parity but is a no-op; prefilter the source externally for smoother edges.
- **Spectral model**: the public docs describe dividing the image into `Steps` spectral bands along a From-to-To path. This build approximates the continuum with exactly three taps (red = From, green = midpoint, blue = To) weighted by Color1/2/3; **Steps** is a documented no-op kept for preset and automation parity.
- **Transform interpolation**: zoom interpolates geometrically (sqrt of From/To z) and rotation/shift linearly between anchored endpoints; as the docs warn, very different From/To angles make linear angle interpolation approximate. If the transforms are set to extreme opposing shifts, each tap may fall outside the frame and return transparent black under No wrap.
- **Early-outs**: Warp Amount 0 skips all coordinate math and uses one nearest source tap scaled by Brightness; Pre-effect matte 0 skips sampling and returns transparent black; Post-effect matte 0 skips warping and returns the untouched source. Wrap No taps outside the source skip sampling.
- **Matte**: optional, sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma one nearest tap, otherwise a fixed 5-tap cross with weights 1 and exp(-0.5). Pre-effect adds one nearest matte tap at the midpoint coordinate.
- **Ranges and clean-room caps**: Center and shifts clamped +/-8 frame units; From/To Z Dist 0.001..64; From/To Rotate +/-3600 degrees; Warp Amount 0..8; Brightness 0..8; colors 0..1; Steps 3..100.
- **Not implemented / shared controls**: crop input parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, preset UI, Show widgets and variable spectral band counts are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: normal no-mask path is three nearest source taps plus three trig pairs and arithmetic; mask adds at most 5 matte taps, Post-effect adds one source tap. Fuel linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpChroma documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpchroma/
- Boris FX Sapphire product page: https://borisfx.com/products/sapphire/
