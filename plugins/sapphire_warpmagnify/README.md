# WarpMagnify

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 WarpMagnify** effect (plug-in id S_WarpMagnify; Sapphire Distort / Warps & Shake category). Only public research documentation was used; no Sapphire source code was copied. Every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

WarpMagnify magnifies an elliptical region within the source like a glass lens. Inside the inner lens radius the source is scaled by the full Magnify Amount (per-axis via Magnify Rel); across the lens edge width the magnification tapers smoothly back to identity. Lens Center, Lens Radius, Lens Rel Width/Height and Lens Rotate shape the ellipse; Lens Edge Shape bends the taper curve. Wrap X/Y chooses how samples outside the source are filled and the optional matte scales the warp amplitude.

## Inputs and output

- **source** (implicit, premultiplied RGBA8): the clip to warp.
- **matte** (optional extra input, role matte, RGBA8): documented Mask input, gated by **use_mask** (default false) because omitted optional inputs sample as zero in DSL v3. The monochrome matte scales warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate.
- **Output**: rgba8, same dimensions, premultiplied RGBA clamped 0..1.

## Clean-room mapping

Pixel centers are (x, y), frame size is (width, height), m = min(width, height).

1. **Lens center and inner radius.** c = ((width-1)/2, (height-1)/2) + Lens Center * width (offsets in frame-width units, isotropic). Inner radius R_in = Lens Radius * 0.5 * m pixels (so the default 0.4 gives 0.2*m). Outer edge radius R_out = R_in * (1 + Lens Edge Width).
2. **Elliptical lens coordinates.** With d = (x,y) - c and Lens Rotate angle a (positive = clockwise ellipse), local normalized coordinates are lx = (d.x*cos a + d.y*sin a) / RelWidth and ly = (-d.x*sin a + d.y*cos a) / RelHeight; r = hypot(lx, ly) is compared to R_in. RelWidth > 1 makes the lens wider.
3. **Radial magnification profile.** For r >= R_out, e = 0 (no magnification). For r <= R_in, e = 1 (full magnification). In the edge band define t = clamp((R_out - r)/(R_out - R_in), 0, 1): linear t blended with smoothstep(t) = 3t^2 - 2t^3 for Edge Shape in [0,1] (0 = linear, 1 = smooth), and t blended with t^2 for Edge Shape in [-1,0) (quadratic toe).
4. **Per-axis magnification.** m_x = 1 + (Amplify Amount * clamp(Rel.x, 0.01, 64) - 1) * e, m_y likewise. Each is guarded away from zero (minimum |m| = 0.02 with original sign). Sample coordinate f = c + ((x,y) - c) / (m_x, m_y) componentwise in frame axes. Amount 2 with e = 1 samples at half the offset, i.e. 2x magnification; Amount < 1 shrinks; negative Amount flips inside the lens.
5. **Matte amplitude.** Effective weight w = mask (1 when use_mask is off). q = mix((x,y), f, w); a black matte leaves the source untouched.
6. **Wrap and sampling.** Per axis: No makes coordinates outside [-0.5, size-0.5) transparent black (0,0,0,0); Tile repeats with period size; Reflect mirrors with period 2*size. One nearest source tap (filter 0), channels clamped 0..1. All Opaque forces output alpha 1; Normal and As Premult preserve premultiplied RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| magnify_amount | float | 2 | -32..64 | Amount to scale the image within the magnified region (2 = 2x). Values below 1.0 shrink the image inside the lens; negative values invert it. Docs default 2, range any; clean-room UI cap -32..64. |
| magnify_rel | vec2 | [1,1] | any | Relative horizontal (x) and vertical (y) magnification multipliers: effective magnification is magnify_amount * magnify_rel per axis (clamped 0.01..64 per axis). Docs default [1 1], range 0 or greater. |
| lens_center | vec2 | [0,0] | any | Center of the lens shape as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any. |
| lens_radius | float | 0.4 | 0..8 | Radius of the inner part of the lens as a fraction of half the minimum frame dimension (0.4 -> 0.2*min(W,H) pixels). Within this region the source is scaled by the full magnify amount. Docs default 0.4, range 0 or greater; clean-room cap 8. |
| lens_edge_width | float | 0.5 | 0..8 | Width of the lens edge as a fraction of the inner radius. In the edge area magnification tapers from the full magnify amount at the inner radius to no magnification at radius*(1+edge_width). Docs default 0.5, range 0 or greater; clean-room cap 8. |
| lens_rel_height | float | 1 | 0.1..8 | Relative vertical size of the lens. Increase for a taller ellipse, decrease for a wider one (clamped 0.1..8). Docs default 1, range 0.1 or greater. |
| lens_rel_width | float | 1 | 0.1..8 | Relative horizontal size of the lens. Increase for a wider ellipse, decrease for a taller one (clamped 0.1..8). Docs default 1, range 0.1 or greater. |
| lens_rotate | float | 0 | -3600..3600 | Rotation in degrees of the elliptical lens (positive = clockwise on screen). No visual effect when rel width and rel height form a circle. Docs default 0, range any; clean-room cap +/-3600. |
| lens_edge_shape | float | 1 | -1..1 | Curve of the magnification taper within the lens edge. 0 = linear taper, 1 = smooth S-curve (smoothstep) that reduces the visible lens border; values between interpolate linearly; negative values blend toward a t^2 toe (steeper onset of magnification from the outer border). Docs default 1, range -1 to 1. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*width). Docs default depends on effect. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical out-of-bounds access: No = transparent/black beyond source borders, Tile = repeat copies, Reflect = mirrored copies (period 2*height). Docs default depends on effect. |
| filter | bool | true | undefined..undefined | Documented adaptive resampling toggle. Accepted for parity but a no-op in this clean-room build: sampling is always a single nearest source tap (input_* filter 0) to stay within SDK 1.8.0 fuel; prefilter the source externally if smoother edges are needed. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/transparency handling. All Opaque forces output alpha 1; Normal and As Premult both sample and output the working premultiplied RGBA8 data unchanged (they coincide in this single-sample nearest warp). |
| use_mask | bool | false | undefined..undefined | NinoCut adaptation: enables the optional matte input because omitted optional inputs sample as zero in DSL v3. Keep off when no matte is supplied. When on, the monochrome matte scales the warp amplitude by interpolating the sample coordinate between the untouched source and the warped coordinate. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of matte RGB; Alpha = matte alpha channel. Active only when use_mask is on. |
| blur_mask | float | 0.05 | 0..8 | Softens the matte before use. Clean-room approximation: sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma a single nearest matte tap is used, otherwise a fixed 5-tap cross (center plus +/-sigma on each axis) with Gaussian weights 1 and exp(-0.5). Docs default 0, range 0 or greater; clean-room cap 8. Active only when use_mask is on. |
| invert_mask | bool | false | undefined..undefined | Inverts the matte (1 - mask) so the effect is strongest where the matte is black instead of white. Active only when use_mask is on. |

## Presets

- **default_lens**: Documented Sapphire 2027 defaults: 2x circular lens centered in the frame, radius 0.4, edge width 0.5, smooth edge shape, Reflect wrap.
- **reading_lens**: 1.5x circular reading lens with tighter edge, placed upper right of center.
- **strong_glass**: Heavy 3x glass paperweight lens with a broad 0.8 edge.
- **shrink_lens**: Minifying 0.6x lens that shrinks the center region.
- **oval_tilted**: Rotated elliptical lens: 2.2x, rel width 1.4, rel height 0.8, Lens Rotate 25 degrees.
- **horizontal_stretch**: Anamorphic horizontal-only magnification: Magnify Rel [2, 1], amount 1.6, lens centered lower left with a quadratic edge toe.

## Caps, approximations and fuel

- **Sampling**: one spatial nearest source sample per pixel (input_* filter 0, four channel reads), single shader, no passes or buffers. **Filter** is accepted for parity but is a no-op; prefilter the source externally if smoother edges are needed.
- **Geometry**: the taper profile, lens radius units (fraction of half the minimum frame dimension), elliptical normalization (divide by Rel Width/Height) and per-axis division in frame axes are clean-room choices. Edge Shape linear extrapolation below 0 uses a t^2 toe so the curve stays continuous at t = 0 and 1.
- **Early-outs**: when use_mask is on and the matte is 0 all work is skipped and the original pixel is kept (or alpha 1 for All Opaque). When Lens Radius is 0 or the pixel lies outside R_out, no division/mapping happens and only the identity source pixel is sampled. If Magnify Amount and Rel produce a zero crossing, |m| is clamped to 0.02 so the mapping stays finite.
- **Matte**: optional, sampled only when use_mask is true. Sigma = blur_mask * 0.5 * min(width,height) pixels; below 0.001 sigma one nearest tap, otherwise a fixed 5-tap cross with weights 1 and exp(-0.5) approximating Blur Matte. At most 5 matte taps per pixel.
- **Ranges and clean-room caps**: Magnify Amount clamped -32..64; Magnify Rel clamped 0.01..64 per axis; Lens Radius 0..8; Lens Edge Width 0..8; Lens Rel Width/Height 0.1..8; Lens Rotate capped +/-3600 degrees; Lens Edge Shape -1..1.
- **Not implemented / shared controls**: Show Edge Width / Show Lens Radius / Show Lens Rotate / Show Lens Center on-screen widget toggles are host UI features and not implemented; Crop Input Parameters, Mocha tracking/masks, motion blur, OCIO color management, pixel-aspect overrides and preset UI are outside this single-frame effect. Normal and As Premult coincide on premultiplied RGBA8.
- **Fuel**: default path is a few trig ops, one hypot, one guarded division and one nearest source tap. Masking adds at most 5 nearest matte taps. No loops over image dimensions; fuel is linear in pixel count and HD-viable.

## References

- Research summary: Boris FX Sapphire 2027 WarpMagnify documentation (public docs, revision 9 November 2026), https://borisfx.com/documentation/sapphire/ae/warpmagnify/
