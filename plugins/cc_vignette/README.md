# CC Vignette

NinoCut MainFX effect `com.themikudev.mainfx.cc_vignette` (After Effects 27.0.1 Stylize / Cycore, catalog `fx-native-cc-vignette`).

CC Vignette adds lens-style vignetting (positive Amount darkens edges) or removes it (negative Amount brightens edges), with curvature (Angle of View), position (Center) and highlight protection (Pin Highlights).

## Formula (explicit NinoCut definition)

Adobe/Cycore document the control roles qualitatively but not the falloff function, highlight-pinning algorithm, defaults or ranges. NinoCut uses this deterministic model (screen pixels, y down, pixel centers at integers):

- **Centered coordinates**: `cx = center.x * width`, `cy = center.y * height`; `u = (x - cx) / (width/2)`, `v = (y - cy) / (height/2)`; radius `r = hypot(u, v)` (1.0 at edge midpoints, ~1.414 at corners).
- **Angle of View**: `A` in degrees (0..178, default 50). Half-angle `h = radians(A) / 2`. Ray angle `alpha = atan(r * tan(h))`; natural lens transmission `T = cos(alpha)^4` (cos^4 law). `T = 1` at the center and `A = 0` disables the falloff; larger angles lower `T` toward the edges, increasing curvature.
- **Amount** `a = amount/100` (-1..1):
  - `a >= 0` (darken edges): gain `g = 1 - a * (1 - T)`.
  - `a < 0` (brighten edges / remove vignette): gain `g = 1 / max(1 + |a| * (1 - T), 0.01)`, the inverse of the darkening curve so negative values can undo positive vignetting.
- **Pin Highlights** `P = pin_highlights/100` (0..100, default 0): Rec.709 luminance `Y = 0.2126 R + 0.7152 G + 0.0722 B` of the original straight RGB; highlight mask `m = smoothstep(1 - P, 1, Y)` (when `P > 0`; `m = 0` when `P = 0`). Higher P lowers the start of the pinned band and stretches it across more luminance levels, so more highlights are left unchanged; the mask blends the vignetted value back to the original: `C_out = mix(C * g, C, m)`. At P = 100 essentially the whole image is pinned.
- **Alpha**: straight RGB is processed per channel, clamped 0..1 and re-premultiplied by the unchanged source alpha.
- **Limits**: Amount clamped -100..100, Angle of View clamped 0..178 degrees (keeps tan finite), Pin Highlights clamped 0..100. Cost: one atan, cos and sqrt per pixel.

NinoCut defaults are choices (undocumented by Adobe): Amount 50, Angle of View 50 degrees, Center [0.5, 0.5], Pin Highlights 0.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 50 | -100..100 (percent) | Strength of the vignette. Positive values darken image edges; negative values brighten edges (vignette removal). |
| angle_of_view | float | 50 | 0..178 (degrees) | Curvature/view angle of the vignette: higher values make the cos^4 falloff drop faster toward the edges; 0 degrees disables the falloff. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the vignette in normalized layer coordinates (0..1); [0.5,0.5] is the layer center. |
| pin_highlights | float | 0 | 0..100 (percent) | Pins highlight values so they are left unchanged. Higher values widen the luminance range that is pinned and preserve more highlights. |

## Presets

| Preset | Description |
| --- | --- |
| `subtle_darken` | Gentle edge darkening (Amount 30, Angle of View 40). |
| `strong_vignette` | Heavy dark vignette (Amount 80, Angle of View 90). |
| `brighten_edges` | Removes vignetting by brightening edges (Amount -60). |
| `pinned_highlights` | Darkens edges while pinning the upper 60% luminance range (Amount 70, Angle of View 70, Pin Highlights 60). |
| `off_center` | Vignette centered off to the upper-left (Center [0.35, 0.35]). |

## Notes and limitations

- Output is RGBA8, dimensions same as source; vignette RGB is clamped before premultiplication.
- Center is normalized vec2 (AE uses layer pixel coordinates); values outside 0..1 move the vignette center off-layer.
- Negative Amount brightens edge colors and is clamped to 0..1, so existing clipped highlights stay clipped.
- Animate `amount` for fade-in/fade-out vignettes, `angle_of_view` for breathing curvature, or `center` for roving spotlights.

## Build

`Build.exe --dir plugins\cc_vignette --check --json` then `Build.exe --dir plugins\cc_vignette --json`. License MIT. Original NinoCut DSL v3 implementation.
