# CC Star Burst

NinoCut MainFX effect `com.themikudev.mainfx.cc_star_burst` (clean-room 1:1 remake of the After Effects 27.0.1 / CycoreFX HD Simulation effect **CC Star Burst**, catalog `fx-native-cc-star-burst`).

CC Star Burst breaks the source layer into stars and spreads them through space, animating automatically so the viewer appears to fly through a star field. Documented controls: Grid Spacing, Size, Shading, Scatter, Speed, Phase and Blend w. Original. Output is `rgba8`, same dimensions as the source, premultiplied RGBA.

## Inputs

No required extra inputs. `source` (input 0) is sampled for each star's color (at its assigned position in the layer) and for the final Blend w. Original mix.

## Formula (explicit NinoCut definition)

Adobe/Cycore document the controls qualitatively but not the star-generation mechanism, numeric ranges or defaults. NinoCut uses a deterministic, stateless, gather-based 3D star field, closed-form per pixel:

1. **Grid.** Cell spacing `S = Grid Spacing` pixels. Each grid cell `(gx, gy)` owns one star whose assigned position in the source layer is its cell center `P0 = ((gx + 0.5)*S, (gy + 0.5)*S)`. Star base radius `r0 = max(0.5, 0.5*S*Size/100)` (Size 100% fills the cell; Grid Spacing therefore scales star size too). Star color and alpha are the source sampled bilinearly at `P0` (clamped edges).
2. **Depth layers.** Eight layers `k = 0..7`. Each layer has cycle depth `d = fract(Phase/100 + k/8 + Speed * time * 0.01)`, where `d = 0` is the far plane (original assigned positions, scale 1) and `d -> 1` is the near plane. Perspective scale `s = 1 / (1 - 0.875*d)` (1 at d = 0, 8 at d = 1). Positive Speed moves stars toward the viewer; negative Speed moves them backwards.
3. **Scatter.** Radial zoom around the layer center `C = ((width-1)/2, (height-1)/2)`: `scale = max(0.05, 1 + Scatter/100)`. Star `P0` is drawn at layer position `C + (P0 - C)*scale`: positive Scatter pushes every star radially outward in all directions from the layer center, negative pulls stars inward (opposite direction), and 0 places every star at its assigned position. The zoom is inverted exactly per pixel, `A = C + (T - C)/scale`, where `T = C + (p - C)/s` is the pixel projected back into layer space; the cell containing `A` supplies the single candidate star, so no neighbor search is needed. For negative Scatter the star radius is shrunk by `min(1, scale)` so a star never exceeds its cell.
4. **Screen projection and shape.** Star screen center `= C + (P0 - C)*scale*s`, screen radius `R = r0 * min(1, scale) * s`. Normalised offsets `nx = (x - starX)/R`, `ny = (y - starY)/R`. Four-point star profile: `v = sqrt(|nx|) + sqrt(|ny|)` (astroid), radial `r = hypot(nx, ny)`; `profile = clamp(1.15 * max(0, 1 - v)^1.6 + 0.45 * max(0, 1 - r)^2, 0, 1)`, giving a bright concave 4-point star with a soft core. **Shading:** `shd = clamp(1 - (Shading/100)*r, 0, 2)`; positive Shading darkens stars toward their edge, negative Shading brightens them toward the edge (up to 2x), adding a 3D rim sense. A near-plane fade `dfade = clamp((1 - d)/0.15, 0, 1)` removes the wrap back to the far plane.
5. **Color and layering.** Factor `f = profile * shd * dfade`; premultiplied star contribution is `srcRGB(P0) * f` and alpha `clamp(srcA(P0) * f, 0, 1)` (RGB clamped to the alpha). Layers accumulate with premultiplied "over" in layer order k = 0..7 (far/near ordering changes over time as layers cycle).
6. **Blend w. Original.** `b = clamp(Blend/100, 0, 1)`; result = `mix(starField, source, b)` componentwise on premultiplied RGBA. 100% gives only the original source layer, 50% an even blend, 0% only the star field. Channels are clamped to [0, 1] with `r,g,b <= a`.

## Defaults and NinoCut choices

Adobe/Cycore do not publish numeric defaults or ranges. NinoCut clean-room defaults: Grid Spacing 24 px, Size 35%, Shading 30, Scatter 20%, Speed 50, Phase 0%, Blend w. Original 0%.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| grid_spacing | float | 24 | 4..200 (px) | Star grid spacing; tighter spacing gives more stars and scales star size. |
| size | float | 35 | 5..100 (%) | Star size relative to half a grid cell (100% fills the cell). |
| shading | float | 30 | -100..100 | Rim shading: positive darkens toward the edge, negative brightens toward the edge. |
| scatter | float | 20 | -90..300 (%) | Radial scatter around the layer center: positive outward, negative inward, 0 = assigned positions. |
| speed | float | 50 | -500..500 | Travel speed toward the viewer; negative travels backwards. |
| phase | float | 0 | 0..100 (%) | Shifts the depth animation cycle to align the effect with the layer. |
| blend_with_original | float | 0 | 0..100 (%) | Blend with the source: 100 = source only, 50 = even blend, 0 = effect only. |

## Presets

- **warp_field**: default balanced star field (Spacing 24, Size 35, Shading 30, Scatter 20, Speed 50).
- **classic_tunnel**: grid-aligned unscattered stars, Spacing 20, Size 30, Shading 15, Scatter 0, Speed 80.
- **hyperspace**: dense fast stars, Spacing 14, Size 55, Shading 55, Scatter 80, Speed 260, Phase 10.
- **soft_edges**: negative Shading -45 (bright rims), Spacing 26, Size 40, Scatter 30, Speed 35, Phase 25.
- **blend_overlay**: 50% blend with the original layer, Spacing 22, Size 32, Scatter 12, Speed 45, Phase 60.
- **slow_drift**: backwards slow inward drift, Speed -20, Scatter -25, Phase 30, Blend 20.

## Caps, approximations and fuel

- **Clean-room model:** Adobe/Cycore do not document the star-field mechanism, numeric ranges or defaults. The eight-layer cycling depth model, the astroid 4-point star profile, the rim shading formula and the radial zoom interpretation of Scatter (percent around layer center, exactly invertible) are explicit clean-room definitions matching the documented qualitative behavior. Random per-star variation is not documented and not added.
- **Scatter units:** Scatter is a radial zoom percentage around the layer center (not individual random jitter): positive values move stars farther from the center in all directions, negative values pull them inward toward the center. At Scatter 0 every star sits at its assigned source grid position (at depth scale 1).
- **Gather cap:** each pixel evaluates exactly eight candidate stars (one per depth layer) and samples the source once per layer when the star profile is non-zero (at most 8 bilinear taps for stars plus 1 for the final source blend), no passes or buffers.
- **Near-plane wrap:** layers fade out over the nearest 15% of the depth cycle (d > 0.85) to hide the wrap from near back to far; with negative Speed the same fade hides stars entering from the near plane.
- **Star bounds:** stars are centered on grid cell centers and sized to at most half a cell (and shrunk for negative Scatter), so a single cell lookup is exact; stars never clip at cell borders.
- **Depth order:** layers accumulate with premultiplied over in layer index order; stars from different depths are not sorted per pixel.
