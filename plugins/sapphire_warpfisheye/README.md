# WarpFishEye

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpFishEye** effect (plug-in id S_WarpFishEye; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpFishEye expands the center of the source clip as if seen through a fish-eye lens. Amount controls the distortion (negative values shrink the center for "bug eye" looks), Center places the optical axis, Z Dist zooms, Rotate turns the result about the center, and Shift Orig translates the source before the lens is applied. Wrap X/Y chooses how samples outside the source are filled. The optional matte scales the warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. The monochrome matte scales warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), m = min(width, height).

1. **Optical center.** o = ((width-1)/2, (height-1)/2) + Center * width (Center is a normalized offset from the frame center in frame-width units, y also uses width for isotropic units; [0,0] is the frame center).
2. **Rotate and Z Dist.** Let p = (x,y) - o. Inverse rotation (positive Rotate = clockwise on screen): r = (p.x*cos + p.y*sin, -p.x*sin + p.y*cos) * ZDist. ZDist > 1 samples farther out and shrinks the image; ZDist < 1 enlarges it.
3. **Fish-eye radial map.** Normalize d = hypot(r) / R with R = 0.5*m, and k = Amount / (1 + |Amount|) (so k stays in (-1,1) for any Amount; k = 0.5 at the default Amount 1). The radial sampling scale is s = 1 - k*(1 - d^2): at the center s = 1 - k (2x magnification at Amount 1, since s approaches 0 as Amount grows), s = 1 at d = 1, and s > 1 for d > 1 so outer areas are compressed. The warped coordinate is f = o + r * s.
4. **Matte amplitude.** Effective weight w = mask (1 when use_mask is off). q = mix((x,y), f, w); a black matte leaves the source untouched.
5. **Shift Orig.** Source translation applied after the radial map in source space: sx = q.x - Shift Orig.x * width, sy = q.y - Shift Orig.y * height (positive Shift Orig moves the image right/down).
6. **Wrap and sampling.** Per axis: No treats coordinates outside [-0.5, size-0.5) as transparent black (0,0,0,0); Tile wraps with period size; Reflect mirrors with period 2*size. Coordinates are then sampled with one nearest source tap (filter 0) and clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 1 | -8..8 | Amplitude of the fish-eye warping. Positive expands the center; negative shrinks the center and expands edges (bug-eye, especially with a larger Z Dist). 0 is identity. Docs default 1, range any; clean-room UI cap +/-8. |
| center | vec2 | [0,0] | any | Center of the fish-eye function as a normalized offset from the frame center in frame-width units ([0,0] = frame center, y also uses width for isotropic units). Docs default [0 0], range any. |
| z_dist | float | 1 | 0.001..64 | Scales the distance of the image. Greater than 1 moves it farther away and makes it smaller; less than 1 moves it closer and enlarges it. Docs default 1, range 0.001 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the result about the center location in degrees (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| shift_orig | vec2 | [0,0] | any | Translates the source image before fish-eye warping (applied in source space after the radial map, x in frame widths, y in frame heights). Docs default [0 0], range any. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default depends on effect. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default depends on effect. |
| filter | bool | true | undefined..undefined | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |
| use_mask | bool | false | undefined..undefined | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | undefined..undefined | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_fisheye**: Documented Sapphire 2027 defaults: Amount 1, Center [0,0], Z Dist 1, Rotate 0, Reflect wrap (about 2x center magnification).
- **subtle_lens**: Gentle glass distortion with slight zoom-in: Amount 0.35, Z Dist 0.95.
- **bug_eye**: Negative Amount -0.8 with Z Dist 1.1 for a wacky center-shrinking bug-eye distortion.
- **rotated_portal**: Strong 1.4 fish-eye rotated 25 degrees around an off-center point.
- **shifted_glass**: Moderate lens with original source shifted and an off-center optical axis.
- **transparent_frame**: Fish-eye with No/No wrap so pixels sampling outside the source become transparent.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. **Filter** is accepted for parity but is a no-op; prefilter the source externally if smoother edges are needed.
- **Geometry**: the exact radial transfer function is undocumented. This build uses the bounded rational k = Amount/(1+|Amount|) and s = 1 - k*(1 - d^2), which is identity for Amount 0 and has non-vanishing center scale for every finite Amount. Center offsets use frame-width units (isotropic); Shift Orig uses frame width for x and frame height for y.
- **Early-out**: when use_mask is on and the matte is 0, all mapping and resampling are skipped and the original pixel is kept (or alpha 1 for All Opaque).
- **Matte**: optional, sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma one nearest tap, otherwise a fixed 5-tap cross with Gaussian weights 1 and exp(-0.5) approximating Blur Matte. At most 5 matte taps per pixel.
- **Ranges and clean-room caps**: Amount clamped to +/-8 (docs say any); Z Dist 0.001..64; Rotate capped +/-3600 degrees.
- **Not implemented / shared controls**: Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, preset UI and widgets are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: default path is one nearest source tap, one hypot, one atan-free rational map and a few trig ops for Rotate (bounded constant work). Masking adds at most 5 nearest matte taps. No loops over image dimensions; fuel is linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpFishEye documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpfisheye/
