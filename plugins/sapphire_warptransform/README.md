# WarpTransform

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpTransform** effect (plug-in id S_WarpTransform; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpTransform warps the source with a combination of linear transformations: Scale (per-axis relative size), Shift (translation), Z Dist (zoom), Rotate, Shear, and 3D Swivel/Tilt with perspective Amount. Wrap X/Y chooses how samples outside the source are filled and the optional matte scales warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. The monochrome matte scales warp amplitude by interpolating the sample coordinate between the untouched source and the fully transformed coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), hw = 0.5*width, c = ((width-1)/2, (height-1)/2). Inverse mapping from output pixels to source pixels:

1. **Normalized output coordinates.** u = (x - cx)/hw, v = (y - cy)/hw (isotropic, y uses the half-width so rotation and 3D stay square for any aspect ratio).
2. **Inverse Shear.** q = (u - Shear.x * v, v - Shear.y * u), the inverse of forward x' = x + Shear.x*y, y' = y + Shear.y*x.
3. **Inverse Rotate.** r = (q.x*cos a + q.y*sin a, -q.x*sin a + q.y*cos a) with a = radians(Rotate); positive Rotate turns the result clockwise on screen.
4. **Z Dist and Scale.** s0 = (r.x * ZDist / Scale.x, r.y * ZDist / Scale.y), with Scale components guarded to |Scale| >= 0.01 preserving sign. ZDist > 1 samples farther out and shrinks the image; Scale.x = 2 halves the sampling coordinate and doubles the horizontal image size.
5. **3D Swivel/Tilt with perspective.** With t = radians(Tilt), w = radians(Swivel), R = Ry(w) * Rx(t) and perspective strength k = 0.15 * Perspective Amount (range 0.0375..0.6). The forward projection is U = Xr/(1 - k*Zr), V = Yr/(1 - k*Zr) after rotating source point (Xs, Ys, 0) by R. Inverting on the rotated z = 0 plane with normal n = R*(0,0,1) = (cos t sin w, -sin t, cos t cos w): Zr = -(n.x*s0.x + n.y*s0.y) / (n.z - k*(n.x*s0.x + n.y*s0.y)) (denominator guarded to +/-0.0001), Xr = s0.x*(1 - k*Zr), Yr = s0.y*(1 - k*Zr), then (Xs, Ys) = R^T (Xr, Yr, Zr).
6. **Pixels and Shift.** f = c + (Xs, Ys)*hw - (Shift.x*width, Shift.y*height). Positive Shift moves the image right/down.
7. **Matte amplitude.** Effective weight w = mask (1 when use_mask is off). q = mix((x,y), f, w); a black matte leaves the source untouched.
8. **Wrap and sampling.** Per axis: No makes coordinates outside [-0.5, size-0.5) transparent black (0,0,0,0); Tile repeats with period size; Reflect mirrors with period 2*size. One nearest source tap (filter 0), channels clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| scale | vec2 | [1,1] | any | Scales the relative horizontal (x) and vertical (y) size of the source image: 2 makes the image twice as wide/tall, 0.5 half, negative values flip. Values near zero are guarded to +/-0.01 in the shader. Docs default [1 1], range any. |
| shift | vec2 | [0,0] | any | Translates the source image in frame units (x in frame widths, y in frame heights; positive moves the image right/down). Docs default [0 0], range any. |
| z_dist | float | 1 | 0.001..64 | Scales the distance of the image. Greater than 1 moves it farther away and makes it smaller; less than 1 moves it closer and enlarges it (Z Dist > 1 shrinks, Scale > 1 enlarges). Docs default 1, range 0.001 or greater; clean-room cap 64. |
| rotate | float | 0 | -3600..3600 | Rotates the source image by this angle in degrees (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| swivel | float | 0 | -360..360 | Rotates the image left or right in 3D about the vertical axis (degrees). Combine with Tilt for diagonal axes; angles near +/-90 degrees are nearly edge-on and degenerate. Docs default 0, range any; clean-room cap +/-360. |
| tilt | float | 0 | -360..360 | Rotates the image up or down in 3D about the horizontal axis (degrees). Combine with Swivel for diagonal axes; angles near +/-90 degrees are nearly edge-on and degenerate. Docs default 0, range any; clean-room cap +/-360. |
| perspective_amount | float | 1 | 0.25..4 | Controls the amount of lens telescoping while applying Swivel and Tilt: increase for stronger perspective. Clean-room projection strength k = 0.15 * perspective_amount (0.0375 near-orthographic at 0.25, 0.6 strong at 4). Docs default 1, range 0.25 to 4. |
| shear | vec2 | [0,0] | any | Shears the source image horizontally (x) and vertically (y); x skews rows by y and y skews columns by x (clamped +/-16 per axis in the shader). Docs default [0 0], range any. |
| wrap_x | enum | "No" | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default depends on effect. |
| wrap_y | enum | "No" | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default depends on effect. |
| filter | bool | true | undefined..undefined | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |
| use_mask | bool | false | undefined..undefined | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | undefined..undefined | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_identity**: Documented Sapphire 2027 defaults: Scale [1,1], Shift [0,0], Z Dist 1, Rotate/Swivel/Tilt 0, Perspective 1, Shear [0,0], Wrap [No, No] (identity).
- **push_in**: 1.25x push-in with a small up-right pan; No wrap shows nothing outside the source.
- **swivel_card**: Three-quarter 3D card turn: Swivel 25 degrees with Perspective Amount 1.5, keeping default No wrap for transparent corners.
- **dutch_tilt**: Dutch angle with slight top/bottom tilt and zoom: Rotate 12, Tilt 8, Scale 1.2, Perspective 1.2, Shift [0.05, 0].
- **tilted_title**: Tilted title card: Tilt 30, Swivel -20, Perspective 2, Scale [0.8,0.8] with transparent corners.
- **sheared_slide**: Sheared and slightly rotated slide-in look: Shear [0.25, 0], Scale [1.1, 1.1], Rotate -6.
- **mirror_tile**: Rotated 1.6x zoom with Reflect/Reflect wrap for a mirrored tiled fill.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. **Filter** is accepted for parity but is a no-op; prefilter the source externally if smoother edges are needed.
- **3D model**: the exact projection convention and perspective strength are undocumented. This build uses a pinhole projection with k = 0.15 * Perspective Amount on half-width-normalized coordinates, R = Ry(Swivel) * Rx(Tilt), and requires the output pixel to back-project onto the rotated source plane. Swivel/Tilt near +/-90 degrees makes the plane nearly edge-on: the denominator guard keeps results finite and most pixels fall outside the source (transparent under No wrap). Scale > 1 enlarges, Z Dist > 1 shrinks. Shear is a direct linear inverse; Shift and Center use frame units (Shift x in frame widths, y in frame heights).
- **Early-outs**: when use_mask is on and the matte is 0 all mapping and resampling are skipped and the original pixel is kept (or alpha 1 for All Opaque). Out-of-bounds pixels under No wrap skip sampling and write transparent black.
- **Matte**: optional, sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma one nearest tap, otherwise a fixed 5-tap cross with weights 1 and exp(-0.5) approximating Blur Matte. At most 5 matte taps per pixel.
- **Ranges and clean-room caps**: Z Dist 0.001..64; Rotate capped +/-3600 degrees; Swivel/Tilt capped +/-360 degrees; Perspective Amount 0.25..4; Shear clamped +/-16 per axis; Scale guarded at |Scale| >= 0.01.
- **Not implemented / shared controls**: Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides, preset UI and widgets are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: single path per pixel: one hypot-free 3D back-projection (trig + one guarded division), one nearest source tap, constant branches. No loops. Masking adds at most 5 nearest matte taps. Fuel linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpTransform documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warptransform/
