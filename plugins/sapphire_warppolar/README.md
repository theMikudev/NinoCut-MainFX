# WarpPolar

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpPolar** effect (plug-in id S_WarpPolar; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpPolar warps the source clip into a rounded disk. The source vertical axis maps between Inner Radius (bottom edge) and Outer Radius (top edge), while the horizontal axis rotates around Center according to Angle Repeats and is offset by Angle. Stretch makes the disk oval, Wrap X/Y chooses how samples outside the source are filled, Soften Outer/Inner Edge and Soften Seam smooth disk and copy boundaries, and the optional matte can be applied post-effect or pre-effect.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. **Post-effect** (default): output = mix(source at output pixel, warped disk, mask at output pixel). **Pre-effect**: output = warped sample * mask at the warped source coordinate (matte applied to the source before the effect's compositing).
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), base radius R = 0.5*min(width, height).

1. **Center and disk coordinates.** c = ((width-1)/2, (height-1)/2) + Center * width (Center offsets in frame-width units, isotropic). With Stretch clamped 0.01..64, nx = (x - cx)/(R*Stretch.x), ny = (y - cy)/(R*Stretch.y), normalized radius rho = hypot(nx, ny) and polar angle theta = atan2(ny, nx). Inner and Outer Radius are in units of R (fractions of half the minimum frame dimension), so the defaults 0.028 and 0.84 place the disk from 0.014*min to 0.42*min around the center.
2. **Radial source coordinate.** t = (rho - Inner)/(Outer - Inner) (denominator guarded to +/-0.0001). t = 0 at the Inner Radius maps the source bottom edge (v = 1) and t = 1 at the Outer Radius maps the source top edge (v = 0): sy = (1 - t)*(height - 1). Values of t outside [0,1] fall outside the disk.
3. **Angular source coordinate.** Angle rotates the result clockwise on screen: theta_s = theta - radians(Angle). Copy coordinate ccopy = (theta_s / (2*pi) + 0.5) * Angle Repeats, and sx = ccopy * width - 0.5. At the default Wrap X = Tile, integer Angle Repeats gives that many full copies around the disk; non-integer values give a spiral fan; Wrap X = No leaves extra copies at the seam side transparent and Reflect mirrors them.
4. **Disk edges and softening.** Coverage starts at 1 inside 0 < t < 1 and 0 outside (so pixels outside the disk are transparent black). Soften Outer Edge (width s_o in radius units) converts to fraction f_o = s_o/|Outer - Inner| and multiplies coverage by edge((1 - t)/f_o); Soften Inner Edge does the same with edge(t/f_i). edge() is linear (feather) or smoothstep 3x^2-2x^3 (blur, default). Coverage multiplies all four premultiplied channels, approximating a soft/blurred disk border.
5. **Seam softening.** With sw = clamp(Soften Seam, 0, 2) * 0.25 copy widths, when the fractional part cf of ccopy lies within sw of 0 or 1, a second mirrored source tap at copy coordinate -cf (for cf < 0.5) or 2 - cf (for cf >= 0.5) is blended in with weight 0.5*(1 - smoothstep(0, sw, distance to seam)). At the seam both sides therefore mix 50/50, fading to the normal single tap at distance sw. This approximates Soften Seam without a wider blur pass.
6. **Wrap and sampling.** Per axis: No makes coordinates outside [-0.5, size-0.5) transparent black; Tile repeats with period width/height; Reflect mirrors with period 2*width/2*height. Sampling uses one nearest source tap (filter 0; a second tap only inside the seam blend window). All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| apply_mask | enum | "Post-effect" | Post-effect, Pre-effect | Where the optional matte is applied. Post-effect blends the warped disk over the original source by the matte at the current pixel; Pre-effect multiplies the warped sample by the matte sampled at its source coordinate (matte on the source before effect). Only active when use_mask is on. Docs default Post-effect. |
| angle | float | 0 | -3600..3600 | Rotation of the result in degrees (positive = clockwise on screen). Docs default 0, range any; clean-room cap +/-3600. |
| angle_repeats | float | 1 | 0.01..64 | Number of copies of the source wrapped around the disk. Integer values avoid a seam where the first copy connects to the last; fractional values produce a spiral. Docs default 1, range 0.01 or greater; clean-room cap 64. |
| center | vec2 | [0,0] | any | Center of the disk as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any. |
| stretch | vec2 | [1,1] | any | Scales the horizontal (x) and vertical (y) size of the disk shape (clamped 0.01..64 per axis). Docs default [1 1], range 0.01 or greater. |
| inner_radius | float | 0.028 | -8..8 | Normalized radius (fraction of half the minimum frame dimension) where the bottom edge of the source clip is mapped. Docs default 0.028, range any; clean-room cap +/-8. |
| outer_radius | float | 0.84 | -8..8 | Normalized radius (fraction of half the minimum frame dimension) where the top edge of the source clip is mapped. Docs default 0.84, range any; clean-room cap +/-8. |
| wrap_x | enum | "Tile" | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default depends on effect. |
| wrap_y | enum | "No" | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default depends on effect. |
| filter | bool | true | undefined..undefined | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| soften_outer_edge | float | 0 | 0..4 | Softens/fades the outer disk edge. Clean-room approximation: width in normalized radius units (same units as Outer Radius), converted to a fraction of |Outer - Inner|; 0 disables. Docs default 0, range 0 or greater; clean-room cap 4. |
| soften_inner_edge | float | 0 | 0..4 | Softens/fades the inner disk edge. Clean-room approximation: width in normalized radius units, converted to a fraction of |Outer - Inner|; 0 disables. Docs default 0, range 0 or greater; clean-room cap 4. |
| soften_edge_mode | enum | "blur" | feather, blur | Edge softening curve: feather = linear coverage ramp multiplied into premultiplied RGBA; blur = smoothstep coverage ramp (smoother, default). Active only when an edge soften value is non-zero. |
| soften_seam | float | 0 | 0..2 | Softens the copy seam by blending the two sides across the seam. Clean-room approximation: amount in copy widths (0.25 * soften_seam is blended each side of the seam, capped at half a copy); 0 disables. Docs default 0, range 0 or greater; clean-room cap 2. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |
| use_mask | bool | false | undefined..undefined | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | undefined..undefined | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_disk**: Documented Sapphire 2027 defaults: 1 copy, Angle 0, Inner Radius 0.028, Outer Radius 0.84, Stretch [1,1], Wrap [Tile, No].
- **two_copy_ring**: Two seamless copies wrapped around a fuller disk (inner 0.05, outer 0.9).
- **mirrored_medallion**: Three copies rotated 30 degrees with an oval stretch and softened outer edge and seam.
- **soft_badge**: Single copy badge with feathered inner and outer edges and a clear center hole.
- **spiral_tunnel**: Fractional Angle Repeats 0.5 rotated 15 degrees with full-radius disk from center to rim (spiral wrap).
- **tilted_oval**: Wide oval disk (Stretch [1.5,0.85]) with two mirrored copies, rotated -20 degrees, vertically mirrored wrap inside the disk.

## Caps, approximations and fuel

- **Sampling**: one nearest source sample per pixel (input_* filter 0) on the normal path; one additional nearest tap only when soften_seam > 0 and the pixel lies in the seam window. Single shader, no passes or buffers. **Filter** is accepted for parity but is a no-op; prefilter the source externally for smoother edges.
- **Geometry**: radius units (fraction of half the minimum frame dimension), isotropic Center offsets in frame-width units, seam at theta_s = +/-pi, the sx = copy*width - 0.5 mapping and radial direction (bottom edge at Inner, top edge at Outer) are clean-room reconstructions based on the documented behavior.
- **Soften approximations**: Soften Outer/Inner Edge are implemented as coverage (alpha) fades with smoothstep (blur) or linear (feather) curves rather than variable-radius blurs. Soften Seam is a two-tap mirrored blend across each copy boundary (max 0.5 copy width each side at soften_seam = 2).
- **Early-outs**: when use_mask is on and the matte is 0 the mapping and resampling are skipped entirely: Post-effect returns the untouched source pixel, Pre-effect returns transparent black (matte applied before effect). Out-of-disk or out-of-bounds pixels skip all minimap math and write transparent black (then blend for Post-effect matte). When soften_seam is 0 the second tap and seam math are skipped.
- **Matte**: optional, sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma one nearest tap, otherwise a fixed 5-tap cross with weights 1 and exp(-0.5) approximating Blur Matte. Pre-effect samples this matte at the warped source coordinate; Post-effect at the output pixel.
- **Ranges and clean-room caps**: Angle capped +/-3600 degrees; Angle Repeats 0.01..64; Stretch 0.01..64 per axis in the shader; Inner/Outer Radius clamped +/-8; Soften Outer/Inner Edge 0..4; Soften Seam 0..2.
- **Not implemented / shared controls**: Show Angle / Show Inner Radius / Show Outer Radius widget toggles, Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and preset UI are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: normal path is one nearest source tap, one atan2/hypot and a handful of arithmetic ops per pixel. Soften Seam adds at most one extra nearest tap (in-bounds pixels only). Masking adds at most 5 nearest matte taps. Fuel linear in pixel count, HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpPolar documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warppolar/
