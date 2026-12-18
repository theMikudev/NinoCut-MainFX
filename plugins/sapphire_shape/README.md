# Shape

Clean-room NinoCut MainFX remake of the documented **Boris FX Sapphire 2027 Shape** effect (catalog id `fx-sapphire-shape`, plug-in id S_Shape, Sapphire Render submenu, category *Gradients, Grid & Shape*). Only public research documentation was used; no Sapphire source code was copied, and every formula or unit not stated in the docs is a clean-room choice listed below.

## Behavior

Shape draws one antialiased shape into the frame from a polar sector formula controlled by Points, Pointiness, Roundness, Swirl, Rotate, Rotate Pre Scale, Center, Size, Rel Width and Rel Height. The shape color (Color1 scaled by Brightness1) is drawn over the background color of the shape image (Color0 plus Offset0), optionally blurred (Blur), and then combined with the current layer (source = documented Background) using Shape Only, Mult, Add, Screen, Difference, Overlay or Over. Bg Brightness scales the background first; Opacity selects All Opaque, Normal or As Premult; an optional matte input (gated by Use Mask Input) mixes the result with the original source using Luma/Alpha mask use, Blur Mask and Invert Mask. Output is premultiplied RGBA8 at the same dimensions.

## Inputs and output

- `source` (implicit, premultiplied RGBA8): current layer, used as the documented Background clip and as the source clip for mask mixing and opacity.
- `matte` (optional extra input, role matte, premultiplied RGBA8): documented Mask/Matte input. Because NinoCut samples a missing optional input as zero, mask mixing is gated by the `use_mask` bool (default off, NinoCut adaptation). When on, white areas use the Shape result and black areas keep the source clip. Sampled 1:1 at native pixel coordinates; use the same size as the source.
- Output: `rgba8`, same dimensions, premultiplied RGBA, clamped 0..1.

## Clean-room formulas and defaults

Pixel centers are (x, y), frame size is (width, height); all angles below are radians unless noted.

1. **Center and Size.** `center` is a normalized offset from the frame center in frame-width units (docs default [0 0] = frame center): `cx = (width-1)/2 + center.x*width`, `cy = (height-1)/2 + center.y*width`. Base radius in pixels is `S = Size * 0.5 * width` (default Size 0.5); S is floored at 1e-4 internally. Rel Width (default 1.4) and Rel Height (default 1) stretch the figure along its own axes before the final Rotate.
2. **Inverse mapping.** For each sample point: undo Rotate (clockwise positive, degrees) with `x1 = dx*cos(A)+dy*sin(A)`, `y1 = -dx*sin(A)+dy*cos(A)`; apply Swirl (see 4); undo Rel Width/Height (`x3 = x2/RelWidth`, `y3 = y2/RelHeight`); undo Rotate Pre Scale with the same clockwise inverse using RotatePreScale. Canonical polar coordinates are `rho = hypot(u,v)/S` and `theta = atan2(v,u)`.
3. **Sector profile.** Let N = Points (rounded, 3..500), a = pi/N, phi = angular distance from the nearest point direction (phi = 0 at a point/tip, phi = a midway between points/valley; points sit at theta = 0, 2a, 4a... before rotations). Two radial profiles share tip radius 1 and valley radius m:
   - Straight-edge profile: `r_straight(phi) = 1 / (cos(phi) + K*sin(phi))`, `K = (1 - m*cos(a)) / (m*sin(a))`. This is the exact polar equation of a straight line from the tip (1 at phi 0) to the valley (m at phi a). For m = cos(a) it is a regular N-gon (circumradius 1).
   - Smooth profile: `u = sin(pi*phi/(2a))`, `r_round(phi) = m + (1-m)*(1 - u^e)`.
   - Blend in inverse-radius space: `q = Roundness * min(1, |Pointiness - 1|)`, `1/r = mix(1/r_straight, 1/r_round, q)`, so Roundness has no effect at Pointiness 1 (regular polygon). A sample is inside when `rho <= r(theta)`.
4. **Pointiness mapping** (effective value clamped to -8..8; docs say range any):
   - `P <= 0` (flower): `m = 2^P` (P=0 gives 1, P=-1 gives 0.5, P=-3 gives 0.125), `e = 2` (cosine-like rounded outward lobes; with Roundness 1 the curve is `(1+m)/2 + (1-m)/2*cos(N*theta)`).
   - `0 < P <= 1` (circle to polygon): `m = 1 - P*(1 - cos(a))`, `e = 2 - P`.
   - `P > 1` (star): `m = cos(a) * 2^-(P-1)`, `e = 1` (pointed tips, rounded concave valleys when Roundness > 0).
   - `m` is clamped to 0.002..1 internally. Anchor checks: P=0 with Roundness 1 gives r = 1 (circle, as documented); P=1 gives the regular N-gon regardless of Roundness (documented); P=0 with Roundness 0 gives a regular 2N-gon (clean-room consequence, docs only promise the circle for Roundness 1).
5. **Swirl.** `swirlAngle = Swirl * 0.5 * min(rho1, 1.5)` where `rho1` is the distance from center after final Rotate and before Rel Width/Height, in base-radius units. The sample vector is rotated by -swirlAngle, so the center does not move and the outer edge twists most (at rho1 >= 1.5 the rotation saturates). Positive Swirl twists the rim clockwise; negative twists counter-clockwise (clean-room direction choice; docs do not specify sign). Swirl range -5..5.
6. **Antialiasing and Blur.** Coverage c is the average of 4 inside tests on a 2x2 subpixel grid at pixel offsets (+-0.25, +-0.25). Blur (default 0, range 0..8) applies a normalized 5-tap separable kernel with taps at k*sigma (k = -2..2) and weights exp(-0.5*k^2) to the coverage, with `sigma = Blur * 0.5 * min(width, height)` pixels; blurring coverage and rebuilding the shape image is mathematically identical to blurring the two-color shape image because the mix is linear.
7. **Shape image.** `bg0 = Color0 + Offset0` per RGB channel, `shape = Color1 * Brightness1` per RGB channel, and the full-frame shape image is `S = mix(bg0, shape, c)` per channel (c = blurred coverage; Color params contribute RGB only, alpha components are ignored). S is kept in float until the final clamp. Defaults: Color1 #ffffff, Color0 #000000, Offset0 0, Brightness1 1.
8. **Background and Opacity.** Let the premultiplied source be (sr, sg, sb, sa) and `k = Bg Brightness` (default 1, >= 0). Source straight color is `str = clamp(s/k_max, 0, 1)` per channel with `sa` as unpremultiply divisor (0 when sa = 0). Background working color Cb: Normal uses str with alpha ab = sa; All Opaque uses stored (sr,sg,sb) with ab = 1; As Premult uses stored (sr,sg,sb) with ab = sa. Brightened background color is Cb*k; premultiplied brightened background is (sr,sg,sb)*k.
9. **Combine modes** (per channel):
   - Shape Only: output = S, alpha 1 (no background).
   - Over (default): source-over composite of the shape image with straight color S and alpha c over the brightened background: `out = S*c + (sr,sg,sb)*k*(1-c)`, `outAlpha = All Opaque ? 1 : c + sa*(1-c)` (premultiplied result).
   - Mult `Cb*k * S`; Add `Cb*k + S`; Screen `Cb*k + S - Cb*k*S`; Difference `abs(Cb*k - S)`; Overlay `(Cb*k < 0.5) ? 2*(Cb*k)*S : 1 - 2*(1-Cb*k)*(1-S)`.
   - For the five binary blend modes the shape image is opaque (alpha 1): `out = (1-ab)*S + ab*blend(Cb*k, S)`, output alpha 1. With an opaque Normal source (ab = 1) this reduces to blend(Cb*k, S); with a transparent background (ab = 0) the shape image S shows unchanged. With Bg Brightness 0, Add/Screen/Difference give S, while Mult and Overlay give black for an opaque source (mathematical result of those operators with a black background).
10. **Mask input.** On the matte input, Luma = 0.2126R + 0.7152G + 0.0722B of the decoded matte RGB (ignoring matte alpha; use Alpha mode for mattes whose RGB is uniform white and only alpha varies), Alpha = matte alpha. The raw mask is blurred with the same normalized 5-tap separable kernel using `sigma_m = Blur Mask * 0.5 * min(width, height)` pixels (default Blur Mask 0.05), then optionally inverted (Invert Mask). With Use Mask Input on, final = mix(source premultiplied, result premultiplied, mask) for RGBA, so white uses the Shape result and black keeps the source clip.

## Alpha notes

- NinoCut RGBA8 inputs are premultiplied. Normal mode unpremultiplies the source for color blending and composites in premultiplied alpha; All Opaque forces source alpha to 1 and output alpha to 1; As Premult skips unpremultiplying and feeds stored premultiplied RGB into the blend formulas, writing premultiplied-form output.
- Shape Only and the five binary blend modes output alpha 1 (the shape image is opaque). Over outputs alpha `c + sa*(1-c)` (or 1 for All Opaque), so a shape over a transparent source produces a clean premultiplied shape with coverage alpha.
- Mask mixing is a linear premultiplied mix, preserving valid premultiplication.

## Caps, approximations and limitations

- Clean-room caps (docs say range any or 0 or greater): Size 0..8, Rel Width/Height 0.01..8, Pointiness -8..8, Rotate and Rotate Pre Scale -3600..3600 degrees, Blur and Blur Mask 0..8, Brightness1 0..16, Offset0 -8..8, Bg Brightness 0..16.
- Blur and Blur Mask use a fixed 5-tap separable Gaussian-like kernel (normalized weights exp(-0.5*k^2)); sigma is tied to min(width,height) and is not a pixel-exact Photoshop/Sapphire Gaussian. A shape Blur with large sigma may show slight 5-tap structure on hard edges.
- Blur with Color0 different from Color1 tints soft edges toward Color0 or Offset0 in Over mode (the shape image edge matte); set Color0 equal to Color1 for a clean tint-free soft overlay, or use Screen/Add with black Color0.
- Mask/Matte is sampled 1:1 at source coordinates (no rescale); supply a same-size matte.
- Motion blur, OCIO color management, pixel-aspect override, Mocha tracking/masks, Load/Save Preset buttons and the on-screen widget toggles (Show Size / Show Rotate / Show Center) are UI/host features outside this single-frame effect and are not implemented. Shared Mocha controls are replaced by the optional matte input plus Use Mask Input.
- Because omitted optional inputs sample as zero in DSL v3, use_mask (default off) must be enabled explicitly when passing `--effect-input matte=...`.
- Fuel/loops: 5 passes + shader; closed-form with fixed caps (4 supersample iterations, 5-tap loops). Default path uses 4 pass samples; with Blur and Luma matte blur enabled the worst case is about 32 single-channel pass/matte samples per pixel.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Shape center as a normalized offset from the frame center in frame-width units ([0,0] = frame center). Docs default [0 0], range any; sampled at native pixel centers. |
| size | float | 0.5 | 0..8 (x) | Overall size of the shape. Base radius in pixels = Size * 0.5 * width (default 0.5 = quarter-frame radius; 1.0 reaches the frame edge). Docs range 0 or greater; clean-room cap 8. |
| rel_width | float | 1.4 | 0.01..8 (x) | Horizontal stretch relative to Size; values above 1 make the shape wider. Docs default 1.4, range 0 or greater; clean-room floor 0.01 (0 collapses the shape) and cap 8. |
| rel_height | float | 1 | 0.01..8 (x) | Vertical stretch relative to Size; values above 1 make the shape taller. Docs default 1, range 0 or greater; clean-room floor 0.01 and cap 8. |
| points | int | 5 | 3..500 | Number of points around the edge. With Pointiness 0 and Roundness 1 the shape is a circle and Points has no visible effect. |
| pointiness | float | 0 | -8..8 (ratio) | 0 gives a circle (with Roundness 1), 1 gives a regular polygon, values above 1 give star-like shapes with sharper points, values below 0 give flower-like shapes with outward-rounded lobes. Docs range any; clean-room cap -8..8 (valley radius saturates near the center). |
| roundness | float | 1 | 0..1 (ratio) | How rounded the edges between points are: 0 = straight lines, 1 = smoothly curved. Has no effect when Pointiness is 1 (regular polygon). |
| swirl | float | 0 | -5..5 (radians at edge) | Vortex twist: the sample angle rotates by Swirl * 0.5 * min(radius, 1.5) radians (radius in base-size units), so the center stays fixed and the outer edge rotates most. Positive twists clockwise at the rim, negative counter-clockwise. Try it with large Pointiness. |
| rotate | float | 0 | -3600..3600 (degrees) | Clockwise rotation of the whole shape around its center, applied after Rel Width / Rel Height. Docs range any; clean-room cap -3600..3600. |
| rotate_pre_scale | float | 0 | -3600..3600 (degrees) | Clockwise rotation of the figure around its center before Rel Width / Rel Height are applied; differs from Rotate only when Rel Width differs from Rel Height. Docs range any; clean-room cap -3600..3600. |
| blur | float | 0 | 0..8 (normalized) | Blurs the whole shape image. Clean-room Gaussian approximation: sigma = Blur * 0.5 * min(width, height) pixels, applied as a normalized 5-tap separable kernel (weights exp(-0.5*k^2), k=-2..2) on the shape coverage. 0 disables the blur. |
| brightness1 | float | 1 | 0..16 (x) | Scales the brightness of the shape color (Color1). Docs range 0 or greater; clean-room cap 16. |
| color1 | color | "#ffffff" | color | Color inside the shape. Docs default rgb [1 1 1]; any color alpha component is ignored. |
| color0 | color | "#000000" | color | Color of the background of the shape image (outside the shape, and the edge matte color under Blur/antialiasing). Docs default rgb [0 0 0]. |
| offset0 | float | 0 | -8..8 (intensity) | Adds this value to every channel of Color0; negative values darken the shape-image background for more contrast. Docs range any; clean-room cap -8..8. Clamped with the final output. |
| bg_brightness | float | 1 | 0..16 (x) | Scales the brightness of the background (source layer) before combining with the shape image. If 0, Over/Add/Screen yield the shape image over black. |
| combine | enum | "Over" | Shape Only, Mult, Add, Screen, Difference, Overlay, Over | How the shape image is combined with the Background (source). Shape Only outputs only the shape image. Over alpha-composites the shape (coverage alpha, Color0 edge matte) over the brightened background. Mult/Add/Screen/Difference/Overlay blend the full shape image with the background. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling for the source/background: All Opaque treats the source as fully opaque with output alpha 1; Normal unpremultiplies the source and composites with its alpha; As Premult uses stored premultiplied RGB directly (no unpremultiply) and outputs premultiplied-form values. |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional matte input because omitted inputs sample as zero in DSL v3. When on, white mask areas use the Shape result and black areas keep the source clip. Keep off when no matte is supplied. |
| mask_use | enum | "Luma" | Luma, Alpha | How the matte input becomes a monochrome mask: Luma = Rec.709 luminance (0.2126R + 0.7152G + 0.0722B) of the stored matte RGB; Alpha = the matte alpha channel. Active only when Use Mask Input is on. |
| blur_mask | float | 0.05 | 0..8 (normalized) | Softens the matte before use: Gaussian sigma = Blur Mask * 0.5 * min(width, height) pixels, approximated by the same normalized 5-tap separable kernel. Docs default 0.05; clean-room cap 8. No effect unless Use Mask Input is on. |
| invert_mask | bool | false | bool | Inverts the blurred matte so the effect applies where the matte is black instead of white. No effect unless Use Mask Input is on. |

## Presets

- `default_ellipse`: documented Sapphire 2027 defaults (white 1.4x ellipse, Combine Over).
- `five_point_star`: gold five-point star on navy shape image (Shape Only, Pointiness 2.2, Rotate -90).
- `flower_lobes`: eight-lobed pink flower (Pointiness -1.5, Shape Only).
- `swirled_starfish`: cyan swirled starfish (Pointiness 3.2, Roundness 0.8, Swirl 1.4, Over).
- `hexagon_screen`: soft warm hexagon Screened over the source (Points 6, Pointiness 1, Blur 0.04).
- `tilted_blossom`: seven-lobed amber blossom stretched, pre-rotated and Overlaid with a neutral gray shape image.
