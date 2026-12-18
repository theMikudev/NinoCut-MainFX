# Magnify

NinoCut MainFX effect `com.themikudev.mainfx.magnify` (After Effects 27.0.1 Distort, catalog `fx-native-magnify`).

Magnify enlarges all or part of an image like a magnifying glass over an area of the layer. Shape and Center define the magnified area, Magnification sets the scale percentage, Link can tie Size and Feather to Magnification, and Opacity, Scaling, Blending Mode and Resize Layer control how the enlarged area is sampled and combined with the original layer. Output is `rgba8` with unchanged dimensions; premultiplied RGBA is used throughout.

## Formula (explicit NinoCut definition)
Adobe documents the controls, the Link and Resize Layer rules, the None blending behavior, and the qualitative meaning of each Scaling mode, but not the internal formulas, numeric defaults, shape option list, or full blending-mode list. NinoCut uses this deterministic model (pixels, y down, pixel centers at integers):

1. **Lens center and scale**: `c = (center.x * width, center.y * height)`; `M = clamp(Magnification, 1, 1000) / 100` (scale factor, 2 = 200%). For pixel `p`: `dx = p.x - c.x`, `dy = p.y - c.y`.
2. **Metric and radius**: **Circle** uses `d = hypot(dx, dy)`; **Square** uses `d = max(|dx|, |dy|)` (a square of half-side Size). `R = Size`, `F = Feather`; with **Link = Size To Magnification**: `R = M * Size`, `F = Feather`; with **Link = Size & Feather To Magnification**: `R = M * Size`, `F = M * Feather`; with **Link = None**: `R = Size`, `F = Feather`.
3. **Coverage**: if `R > 0` and `d <= R`:
   - `F <= 0` (or inner radius `max(R - F, 0) >= R`): `cov = 1` (hard edge).
   - otherwise `cov = 1 - smoothstep(max(R - F, 0), R, d)`: full magnified coverage inside `R - F`, fading smoothly to 0 at `R`.
   Pixels with `d > R` have `cov = 0`.
4. **Inverse magnification mapping**: for pixels with `cov > 0`, the source coordinate is
   `q = c + (dx, dy) / M`.
   For `M > 1`, `q` moves toward the center, so content inside the lens is enlarged by factor M; for `M < 1` content is minified.
5. **Scaling**:
   - **Standard**: nearest-neighbor source sample (`filter = 0`): sharp, pixelated at high magnification.
   - **Soft**: Catmull-Rom bicubic source sample (`filter = 2`): spline interpolation, smoother edges.
   - **Scatter**: deterministic NinoCut model: add deterministic hash jitter to the source coordinate before a nearest-neighbor sample:
     `J = max(M - 1, 0) * 1.5` source pixels;
     `jx = (hash2(x * 0.731 + 13, y * 0.731 + 7) - 0.5) * 2J`, `jy = (hash2(x * 0.731 + 53, y * 0.731 + 29) - 0.5) * 2J`;
     `q' = q + (jx, jy)`. Scatter noise grows with magnification and is zero for `M <= 1`.
6. **Source bounds (clipping/edge handling)**: if `q` (after scatter jitter) lies outside `[0, width - 1] x [0, height - 1]`, the magnified sample is transparent premultiplied `(0, 0, 0, 0)`. Inside the layer the chosen filter samples premultiplied RGBA with clamped addressing (`wrap = clamp`). Thus minification or off-center lenses can pull transparent pixels into the lens.
7. **Opacity**: `w = cov * clamp(Opacity, 0, 100) / 100`; the magnified area alpha is `As = a_mag * w` (magnified area at Opacity% of original layer opacity).
8. **Blending Mode**:
   - **None**: output is the magnified area alone: `(r, g, b, a) = (mag_r, mag_g, mag_b, mag_a) * w`. Outside the magnified area (`cov = 0`) the output is transparent.
   - **Normal, Multiply, Screen, Overlay, Add**: W3C source-over compositing of the magnified source `(Cs, As)` over the original backdrop pixel `(Cb, Ab)`, with straight colors `Cb = orig_rgb / max(Ab, 1e-6)`, `Cs = mag_rgb / max(a_mag, 1e-6)` (clamped 0..1) and blend function `B`: Normal `B = Cs`; Multiply `Cb * Cs`; Screen `Cb + Cs - Cb * Cs`; Overlay `2*Cb*Cs` if `Cb < 0.5` else `1 - 2*(1 - Cb)*(1 - Cs)`; Add `min(Cb + Cs, 1)`.
     Output premultiplied color `Co = As*(1 - Ab)*Cs + As*Ab*B(Cb, Cs) + (1 - As)*Cb_premult`, alpha `Ao = As + Ab*(1 - As)`. Where `cov = 0`, `As = 0` and the original layer passes through unchanged. Note that with partial `w` the magnified coverage is carried by `As` (alpha-weighted source-over), not by a cross-fade of colors.

## Resize Layer limitation (fixed bounds)
After Effects can enlarge the layer bounds when Resize Layer is on so the magnified area extends past the original layer. NinoCut effect plugins must return an image with the source dimensions (`output.dimensions = "same"`), so **layer bounds growth is not possible in the host ABI**. NinoCut keeps the original layer bounds: the magnified area is always clipped to the unchanged frame, and source samples that fall outside the source layer are transparent (step 6). The `resize_layer` parameter is accepted for AE parity, is disabled by any Link value other than None per Adobe's rule, and otherwise has no effect on rendering in NinoCut. To see more content inside the fixed frame, lower Magnification or move Center.

## Defaults and limits (NinoCut choices)
Adobe does not publish numeric defaults, ranges, shape enumeration or the full Blending Mode list. NinoCut defaults: Shape Circle, Center [0.5, 0.5], Magnification 200%, Link None, Size 24 px, Feather 6 px, Opacity 100%, Scaling Soft, Blending Mode Normal, Resize Layer off. Manifest ranges: Magnification 1..1000%, Size 1..4000 px, Feather 0..2000 px, Opacity 0..100%. Shape options are Circle and Square; Blending Mode options are None, Normal, Multiply, Screen, Overlay, Add. Output stays within the source layer dimensions.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shape | enum | "Circle" | Circle, Square | Shape of the magnified area. Circle uses Euclidean distance hypot(dx, dy); Square uses Chebyshev distance max(/dx/, /dy/). Adobe does not enumerate the shape options; Circle and Square are the NinoCut set. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the magnified area in normalized layer coordinates (multiplied by layer width/height). |
| magnification | float | 200 | 1..1000 (%) | Scale percentage of the magnified area. 100 is identity, above 100 magnifies (samples move toward Center), below 100 minifies. Also drives Size and Feather when Link is not None. |
| link | enum | "None" | None, Size To Magnification, Size & Feather To Magnification | None: radius = Size and feather = Feather. Size To Magnification: radius = (Magnification / 100) * Size. Size & Feather To Magnification: radius and feather both scale by Magnification / 100. Any non-None value disables Resize Layer, per Adobe documentation. |
| size | float | 24 | 1..4000 (pixels) | Radius (half-width/half-height) of the magnified area in pixels before Link scaling. For Square, Size is the half-side length. |
| feather | float | 6 | 0..2000 (pixels) | Soft edge width in pixels before Link scaling: full magnified coverage inside radius - feather, fading with smoothstep to zero at radius. 0 produces a hard edge. |
| opacity | float | 100 | 0..100 (%) | Opacity of the magnified area as a percentage of the original layer opacity; multiplies the magnified area alpha before blending/compositing. |
| scaling | enum | "Soft" | Standard, Soft, Scatter | Standard: nearest-neighbor sampling, sharp but pixelated at high magnification. Soft: Catmull-Rom bicubic spline sampling, smoother edges. Scatter: nearest-neighbor sampling with deterministic hash-based per-pixel scatter jitter that grows with magnification. |
| blending_mode | enum | "Normal" | None, Normal, Multiply, Screen, Overlay, Add | None: output contains only the magnified area and is transparent outside it. Normal/Multiply/Screen/Overlay/Add: composite the magnified area over the original layer with that blend mode using W3C source-over alpha compositing. Adobe names None but does not enumerate the other modes; those five are the NinoCut set. |
| resize_layer | bool | false | bool | Accepted for After Effects parity. NinoCut effects must return the source dimensions, so layer bounds cannot grow: the magnified area is always clipped to the same layer bounds. Setting Link to any value other than None disables it per Adobe docs; in NinoCut it has no effect on rendering because bounds are fixed. |

## Presets
| Preset | Description |
| --- | --- |
| magnifying_glass | Classic 2x circular magnifying glass composited over the original layer. |
| pixel_zoom | Hard-edged 4x Square pixel zoom using Standard nearest-neighbor scaling. |
| scatter_zoom | 3x circular zoom with deterministic scatter noise and soft edge. |
| soft_focus | Large feather 2.5x glass at 90% opacity. |
| link_growth | Size and Feather both scale with Magnification (150%) via Link. |
| cutout_lens | Blending Mode None: only an off-center 1.8x lens remains visible, transparent outside. |

## Notes and limitations
- With Blending Mode None the whole layer outside the lens becomes transparent by design (matching Adobe's note that None displays transparent pixels around the magnified area). Use Normal (the NinoCut default) for a glass laid over the original image.
- Scatter uses deterministic hash noise tied to output pixel coordinates, so it is stable across frames for a static lens and changes as the lens moves or magnifies. Scatter is not animatable as a parameter.
- `magnification` and `opacity` (and Center, Size, Feather) are animatable. Link is a static enum; animating Magnification with a non-None Link also moves/scales the lens.
- Soft sampling uses one Catmull-Rom bicubic 4-channel sample; Standard and Scatter use one nearest-neighbor 4-channel sample. Single pass, closed-form per pixel, no loops, well inside the 200M per-frame fuel budget.
- Alpha inside the lens is sampled from the source alpha (magnified together with RGB); feathered and semi-transparent pixels are handled in premultiplied RGBA.

## Build
`Build.exe --dir plugins\magnify --check --json` then `Build.exe --dir plugins\magnify --json`.
License MIT. Original NinoCut DSL v3 implementation.
