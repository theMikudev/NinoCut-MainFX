# Camera Lens Blur

NinoCut MainFX effect `com.themikudev.mainfx.camera_lens_blur` (After Effects 27.0.1, Blur & Sharpen, catalog `fx-native-camera-lens-blur`). Output is `rgba8`, same dimensions, premultiplied RGBA.

Camera Lens Blur produces lens-style defocus blur with an adjustable iris (Shape, Roundness/blade curvature, Aspect Ratio, Rotation, Diffraction Fringe), highlight boosting for blooming defocus and bokeh (Gain, Threshold, Saturation), edge behavior (Repeat Edge Pixels), an optional linear working space, and an optional blur/depth map with Channel and Blur Focal Distance for depth-of-field blur. It is the NinoCut replacement for the older Lens Blur effect.

## Optional input

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| depth | map | no | Optional depth / blur map supplied with `--effect-input depth=<image>`. Sampled bilinearly 1:1 at layer pixel coordinates with clamped edges (NinoCut cannot read extra-input dimensions, so no stretch/resize is performed; pre-size the map to the layer). Read only when `depth_map_channel` is not None. If omitted while a channel is selected it reads as 0 (black). |

## Formula (explicit NinoCut definition)

All inputs are premultiplied RGBA8. Parameters are clamped to their declared ranges.

**1. Local blur radius (depth of field).** With `depth_map_channel` = None, `R_local = clamp(Blur Radius, 0, 50)`. Otherwise sample the `depth` input at the pixel and derive scalar map value `M`: Luminance = `0.2126*R + 0.7152*G + 0.0722*B` of the stored (premultiplied) RGB; Color = `max(R, G, B)` of stored RGB; Alpha = stored alpha. Let `f = Blur Focal Distance` (0..1). The map value equal to `f` gets zero blur; the maximal distance from `f` gets full blur:

`R_local = clamp(Blur Radius, 0, 50) * clamp(|M - f| / max(max(f, 1 - f), 0.001), 0, 1)`.

With the default `f = 0` this is `R_local = Blur Radius * M` (black = sharp, white = full blur). If `R_local < 0.001`, the source pixel is returned unchanged (identity, no highlight boost).

**2. Iris footprint and the 18 radial taps.** The loop runs from `k = 0` to 17 with a fixed pattern:

- 6 inner-ring taps (`k = 0..5`) at ring radius `rho = 0.5` and angles `60*k + 30` degrees.
- 12 outer-ring taps (`k = 6..17`) at ring radius `rho = 1` and angles `30*(k-6)` degrees (multiples of 30 degrees, aligned with the vertices of Triangle, Square and Hexagon).

For a polygon Shape with `n` sides (Triangle 3, Square 4, Pentagon 5, Hexagon 6, Heptagon 7, Octagon 8; Circle has no polygon term), the polygon boundary radius at tap angle `t` (radians, vertex at angle 0) is

`r_poly(t) = cos(pi/n) / cos(mod(t, 2*pi/n) - pi/n)`

(normalized so vertices lie at radius 1). Roundness (blade curvature) blends between a circle (+1) and a pinched star-like polygon (-1): `r_shape = r_poly + Roundness * (1 - r_poly)`, with `r_shape = 1` for Circle. The local tap offset is stretched horizontally by Aspect Ratio, rotated by Rotation (positive = clockwise on screen), scaled by `rho * r_shape * R_local`, and added to the pixel:

`lx = rho * r_shape * cos(t) * Aspect Ratio`, `ly = rho * r_shape * sin(t)`;
`dx = (lx*cos(Rot) - ly*sin(Rot)) * R_local`, `dy = (lx*sin(Rot) + ly*cos(Rot)) * R_local`.

**3. Ring weights and Diffraction Fringe.** Let `g = clamp(Diffraction Fringe, 0, 500) / 500`. Per-tap weights are

- inner taps: `w_i = (1 - g) / 18` (ring total `(1 - g)/3`),
- outer taps: `w_o = ((1 - g) * 2/3 + g) / 12` (ring total `(1 - g) * 2/3 + g`).

The weights always sum to 1 inside the layer. At 0 the 18 taps are weighted uniformly (inner total 1/3, outer 2/3, matching the 0.5:1 ring radii and 6:12 tap counts); at 100 the outer ring is mildly emphasized (natural halo); at 500 the inner weight is 0 and all blur energy lies on the outer ring at the iris boundary, emulating a catadioptric (mirror-lens) halo. Out-of-bounds taps are skipped when Repeat Edge Pixels is off, lowering the accumulated weight so borders fade (no renormalization).

**4. Per-tap highlight boost and linear working space.** For each in-bounds tap, sample bilinearly (clamped edges when Repeat Edge Pixels is on) and recover straight RGB `S = premul / A` (0 if `A <= 1e-5`). If Use Linear Working Space is on, decode approximately with gamma 2.0 (`S <- S * S`). Compute Rec.709 luminance `L` of `S`. Highlight mask `over = clamp((L - Threshold) / (1 - Threshold), 0, 1)` (0 when Threshold >= 0.999), energy factor `E = Gain * over`, normalized chroma `C = S / max(L, 1e-4)`, `sat = Saturation / 100`. Boosted straight color:

`S' = S + E * L * mix(1, C, sat)`.

At sat = 1 this is `S * (1 + E)` (brightness increased relative to how far above Threshold the pixel is); at sat = 0 the extra energy is neutral white, pushing boosted highlights toward white. When Gain = 0, `S' = S` regardless of Saturation. Downstream, taps are weighted by premultiplied values:

`acc_rgb += w * S' * A`, `acc_a += w * A`.

**5. Output.** `A_out = clamp(acc_a, 0, 1)`. Without linear working space, output premultiplied RGB is `clamp(acc_rgb, 0, 1)`. With linear working space, straight linear RGB `acc_rgb / acc_a` is clamped, re-encoded with square root, and re-premultiplied by `acc_a`; alpha is unchanged.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_radius | float | 10 | 0..50 (pixels) | Out-of-focus blur radius in pixels (0..50 NinoCut cap; AE documents radii up to 500). Scales the iris footprint; 0 is identity. With a depth map, the local radius is Blur Radius times the map distance factor. |
| shape | enum | "Circle" | Circle, Triangle, Square, Pentagon, Hexagon, Heptagon, Octagon | Iris polygon shape. Polygons have vertices at radius 1 (circumradius) and are sampled at 30-degree radial tap angles; Circle uses a uniform radius. |
| roundness | float | 0 | -1..1 (-1..1) | Blade curvature / roundness for polygonal shapes: 0 keeps the polygon, +1 bulges edges out to a circle, -1 pinches edges inward into a star-like polygon. No effect on Circle. |
| aspect_ratio | float | 1 | 0.25..4 (x/y ratio) | Stretches the iris footprint horizontally (values > 1) or vertically (values < 1) before rotation. |
| rotation | float | 0 | -360..360 (degrees) | Rotates the iris shape and aspect axis; positive rotates clockwise on screen. |
| diffraction_fringe | float | 0 | 0..500 (0..500) | Pushes blur energy from the iris interior to the outer ring: 0 = even tap weighting, 100 = visible halo, 500 = all energy on the outer ring (catadioptric ring). |
| highlight_gain | float | 0 | 0..10 (x (relative gain)) | Extra energy fed into pixels brighter than Highlight Threshold before blur: brightness is scaled by 1 + gain * over, where over ramps 0..1 from Threshold to 1. 0 disables highlight boosting. |
| highlight_threshold | float | 0.8 | 0..1 (luminance 0..1) | Luminance above which highlights are boosted. Pixels brighter than Threshold are boosted more the further above it they are; 0 boosts any non-black pixel, 1 disables boosting for 0..1 inputs. |
| highlight_saturation | float | 100 | 0..100 (percent) | Color retained by the boosted highlight energy: 0 adds neutral white energy (pushes highlights toward white), 100 keeps the full tap color. |
| depth_map_channel | enum | "None" | None, Luminance, Color, Alpha | Channel of the optional depth input used as blur map. None ignores the depth input and blurs uniformly by Blur Radius. Luminance = Rec.709 luma of stored RGB; Color = max(R,G,B); Alpha = stored alpha. |
| blur_focal_distance | float | 0 | 0..1 (map value 0..1) | Depth-map value that receives zero blur. Local radius = Blur Radius * clamp(/M - focal/ / max(focal, 1 - focal), 0, 1), where M is the sampled map value. |
| repeat_edge_pixels | bool | true | bool | On: taps outside the layer clamp to edge pixels (bilinear clamp). Off: out-of-bounds taps contribute zero without renormalizing, darkening/fading the border. |
| use_linear_working_space | bool | false | bool | On: straight tap colors are approximately linearized with gamma 2.0 (squaring) before highlight boosting and blur weighting, then re-encoded with square root. Bilinear tap interpolation still occurs in encoded space. |

## Defaults, ranges and NinoCut choices

Adobe documents the controls and their roles (Blur Radius up to 500, Shape, Roundness, Aspect Ratio, Rotation, Diffraction Fringe with described settings 100 and 500, Highlight Gain/Threshold/Saturation, blur-map Layer/Channel/Blur Focal Distance, Edge Behavior / Repeat Edge Pixels, Use Linear Working Space) but not numeric defaults, ranges, shape option lists, or algorithms. NinoCut uses: Blur Radius 0..50 px, default 10 (Adobe's 500 maximum is capped at 50 for fuel/coverage; 18 fixed radial taps cost the same at any radius); Shape options Circle, Triangle, Square, Pentagon, Hexagon, Heptagon, Octagon, default Circle; Roundness (blade curvature) -1..1, default 0; Aspect Ratio 0.25..4, default 1; Rotation -360..360 degrees, default 0; Diffraction Fringe 0..500, default 0; Highlight Gain 0..10, default 0; Highlight Threshold 0..1, default 0.8; Highlight Saturation 0..100 %, default 100; Blur Map Channel None/Luminance/Color/Alpha, default None; Blur Focal Distance 0..1, default 0; Repeat Edge Pixels on; Use Linear Working Space off. NinoCut cannot detect whether an optional input was supplied, so the Layer choice is modeled by `depth_map_channel` (None = no map). The shape formulas, 18-tap ring sampling, ring-energy diffraction mapping, highlight energy formula, and gamma-2.0 linear approximation are explicit NinoCut definitions, not Adobe's algorithm.

## Limits and approximations

- Fixed 18 radial taps (6 inner + 12 outer) per pixel, single shader pass, no intermediate passes; fuel is constant per pixel and independent of Blur Radius.
- Sparse bokeh sampling: because only 18 rays/rings are sampled, small isolated highlights can show a multi-tap ring pattern instead of a perfectly continuous filled disc; larger highlights and smooth backgrounds blur naturally. No continuous disc integration, no per-tap jitter or extra quality levels.
- Blur Radius is capped at 50 px (After Effects documents up to 500). Roundness is clamped to -1..1, Aspect Ratio to 0.25..4, Diffraction Fringe to 0..500, Gain to >= 0 (max 10 in the manifest).
- Diffraction Fringe is a simplified ring-energy redistribution over the existing inner/outer taps, not physical wave optics or a spectral halo.
- Use Linear Working Space is an approximation: tap colors are squared (gamma 2.0) / square-rooted around highlight boosting and weighting, but bilinear tap interpolation still happens on the encoded RGBA8 input, and no exact sRGB piecewise transfer function is applied.
- Highlight Threshold applies to 0..1 encoded (or squared linear) luminance of straight tap color; because inputs are RGBA8 there are no overbright values, so Threshold 1 disables boosting. Transparent taps (alpha <= 1e-5) read as black and are never boosted.
- The depth/blur map is sampled 1:1 at layer coordinates (clamped edges, bilinear) and cannot be detected as missing: selecting a channel without supplying `depth` reads black (M = 0), which is sharp at focal distance 0 and blurs elsewhere.
- With Repeat Edge Pixels off, out-of-bounds taps are skipped without renormalizing weights, so borders fade toward transparent black.
- Alpha is blurred together with RGB using the same tap weights (premultiplied-correct); highlight boosting changes RGB only.

## Presets

- **default_soft**: Circle, Blur Radius 10, no highlight boost, Repeat Edge Pixels on, sRGB working space, no depth map.
- **bokeh_hex**: Hexagon, roundness 0.2, rotation 15, radius 18, Gain 1.5, Threshold 0.7, Saturation 80, linear working space on.
- **bokeh_octagon_halo**: Octagon, roundness -0.25, rotation 22.5, radius 24, Diffraction Fringe 250, Gain 2, Threshold 0.75, Saturation 60.
- **diffraction_halo**: Hexagon, roundness 0.5, radius 16, Diffraction Fringe 100, Gain 1, Threshold 0.8, Saturation 70.
- **catadioptric_ring**: Circle, radius 20, Diffraction Fringe 500 (all energy on outer ring), Gain 1.5.
- **square_anamorphic**: Square, roundness 0.3, Aspect Ratio 2, rotation 10, radius 22, Diffraction Fringe 80, Gain 1.2.
- **white_specular_bokeh**: Heptagon, roundness 0.6, radius 28, Diffraction Fringe 120, Gain 3, Threshold 0.6, Saturation 0.
- **triangle_star_pinch**: Triangle, roundness -1, radius 14, Gain 0.5.
- **heavy_defocus_50**: Circle, maximum radius 50, Gain 0.5, Threshold 0.85.
- **dof_luma_map**: Circle, radius 30, Diffraction Fringe 60, depth map channel Luminance, focal distance 0.25 (supply `--effect-input depth=<image>`).
- **dof_alpha_hex**: Hexagon, roundness 0.4, rotation 20, radius 24, Diffraction Fringe 100, Gain 1.2, Saturation 50, depth map channel Alpha, focal distance 0.5 (supply `depth` input).
- **dof_color_soft**: Pentagon, roundness 0.2, radius 20, Gain 0.8, depth map channel Color, focal distance 0 (supply `depth` input).
- **no_repeat_edges**: Circle, radius 20, Repeat Edge Pixels off (border fades to transparent), no highlight boost.
