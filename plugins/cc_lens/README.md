# CC Lens

NinoCut MainFX effect `com.themikudev.mainfx.cc_lens` (After Effects 27.0.1 Distort / Cycore CC effect, catalog `fx-native-cc-lens`).

CC Lens applies a radial lens distortion around a movable center: the image bends outward (fisheye/barrel bulge) or inward (pincushion) depending on Convergence, with Size setting the extent of the virtual lens. Output is `rgba8` with unchanged dimensions; premultiplied RGBA is resampled together (alpha is distorted with RGB).

## Formula (explicit NinoCut definition)
Adobe and the CycoreFX HD manual document only the three controls (Center, Size, Convergence) and the qualitative behavior: Center positions the virtual lens on the source layer, Size scales its extent, and Convergence sets the strength and direction (outward or inward) of the radial distortion. Numeric defaults, ranges and the internal distortion function are not documented. NinoCut defines:

- **Lens center**: `c = (center.x * width, center.y * height)` (normalized-center convention shared with Twirl / Optics Compensation).
- **Lens radius**: `L = max(0.01 * clamp(Size, 1, 500) * 0.5 * hypot(width, height), 0.5)` px. Size 100% gives a centered lens whose circle reaches the four layer corners; Size 200% gives twice that radius, and so on.
- **Normalized radius**: for output pixel `p`, `dx = p.x - c.x`, `dy = p.y - c.y`, `d = hypot(dx, dy)`. If `d >= L` the pixel is unchanged. Inside the lens `u = d / L` in `[0, 1)`.
- **Convergence**: `k = clamp(clamp(Convergence, -100, 100) / 100, -1, 1)`. Taper weight `w(u) = (1 - u^2)^2` is 1 at the center and falls smoothly to 0 with zero slope at the lens rim.
- **Radial remap**: radial power `a(u) = 1 + k * w(u)`; source normalized radius `r_s = u ^ a(u)` (with `r_s = 0` at `u = 0`). Source coordinate
  `q = c + ((dx, dy) / d) * r_s * L`.
  - **Convergence > 0**: `a > 1`, so `r_s < u` — samples move toward the center, magnifying the middle and compressing content toward the lens rim (fisheye / barrel bulge, content appears bent outward from the center).
  - **Convergence < 0**: `a < 1`, so `r_s > u` — samples move outward, minifying the middle and pulling content inward toward the center (pincushion).
  - **Convergence = 0**: exact identity. At `u -> 1`, `w -> 0` so `a -> 1`, `r_s -> u`: the mapping joins the untouched outside smoothly.
- **Sampling and out-of-bounds**: bilinear filtering with clamped addressing on premultiplied RGBA. If the mapped source coordinate `q` lies outside `[0, width - 1] x [0, height - 1]`, the output pixel is transparent premultiplied `(0, 0, 0, 0)`. This happens mainly for negative Convergence (pincushion) or off-center lenses where the stretched sample radius exceeds the layer; positive Convergence inside a lens that contains the layer keeps samples inside the lens.

## Defaults and limits (NinoCut choices)
Adobe and Cycore document no numeric defaults or ranges. NinoCut defaults: Center [0.5, 0.5], Size 100%, Convergence 50. Manifest ranges: Size 1..500%, Convergence -100..100. At Convergence -100 the center maps with radial power 0 near the middle (strong pincushion pull); at +100 the center uses radial power 2 at the very center, tapering to 1 at the rim. Output stays within the source layer dimensions (no layer growth). Positive Convergence never samples outside the lens; negative Convergence can create transparent regions at/beyond layer edges as documented above.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the virtual lens in normalized layer coordinates (multiplied by layer width/height; [0.5, 0.5] is the layer midpoint). |
| size | float | 100 | 1..500 (%) | Size of the virtual lens as a percentage of half the layer diagonal L0 = 0.5 * hypot(width, height). At 100% a centered lens reaches the layer corners; larger values extend the lens beyond the layer. |
| convergence | float | 50 | -100..100 | Amount and direction of radial distortion. Positive values bend content outward from Center (center magnified, fisheye/barrel bulge); negative values bend content inward toward Center (pincushion/minify); 0 is identity. NinoCut maps Convergence / 100 to a radial power offset. |

## Presets
| Preset | Description |
| --- | --- |
| fisheye | Strong 80 convergence barrel/fisheye bulge across the whole layer. |
| subtle_barrel | Mild 30 convergence wide-angle bulge with a slightly larger lens. |
| pincushion | Negative convergence pulls content inward toward the center. |
| offcenter_wide | Maximum positive convergence with the lens moved to [0.35, 0.4] and shrunk to 80%. |
| tight_fisheye | Compact 60% lens with maximum 100 convergence centered in the layer. |

## Notes and limitations
- Convergence 0 is exact identity. Negative Convergence stretches sampling outward and can show transparent corners/edges when the lens reaches beyond the layer; positive Convergence compresses the rim and stays inside the lens radius.
- Center and Size let you place a compact virtual lens anywhere (for example a 60% lens with Convergence 100 acts as a localized fisheye). A lens larger than the layer with positive Convergence behaves like a full-frame barrel distortion.
- Animate `convergence`, `size` and `center` with keyframes for lens breathing, zoom-through or moving fisheye looks.
- Single pass, one bilinear 4-channel sample per pixel, no loops; comfortably inside the 200M per-frame fuel budget.
- Adobe's effect list marks 32-bit support while the CycoreFX HD 1.8.9 Feature Overview omits CC Lens from its 32-bpc list; NinoCut outputs `rgba8` premultiplied regardless.

## Build
`Build.exe --dir plugins\cc_lens --check --json` then `Build.exe --dir plugins\cc_lens --json`.
License MIT. Original NinoCut DSL v3 implementation.
