# Cartoon

NinoCut MainFX effect `com.themikudev.mainfx.cartoon`, a clean-room 1:1 remake of the documented After Effects 27.0.1 Stylize -> Cartoon effect (research entry `native_n21-stylize.md`).

Cartoon simplifies and smooths shading and colors while adding strokes along edges between features. It lowers contrast in low-contrast areas and raises it in high-contrast areas, ranging from a subtle look to a sketch- or cartoon-like image. Processing follows the three documented stages: (1) a bilateral-style smoothing blur controlled by Detail Radius and Detail Threshold, (2) edge detection and stroke drawing controlled by the Edge group, and (3) luminance/color quantization (posterization) controlled by the Fill group. Edge Enhancement (Advanced) warps pixels toward or away from edges; Edge Black Level and Edge Contrast shape the grayscale Edges-only representation. All parameters are animatable except `render`.

After Effects does not publish the internal formulas, defaults, ranges, bit-depth of the intermediate buffers, or alpha handling for Cartoon. Everything below marked *clean-room* is a deterministic NinoCut choice that reproduces the documented behavior; it is not Adobe's proprietary algorithm.

## Documented controls implemented

| AE control / group | NinoCut parameter | Notes |
| --- | --- | --- |
| Render (Fill, Edges, Fill & Edges) | `render` enum | `Fill & Edges` is the clean-room default. |
| Detail Radius | `detail_radius` (px) | Radius of the bilateral-style smoothing blur. |
| Detail Threshold | `detail_threshold` (%) | Lower preserves fine detail; higher gives a simpler cartoon look. |
| Shading Steps | `shading_steps` | Luminance quantization levels (Fill group). |
| Shading Smoothness | `shading_smoothness` (%) | 0 = crisp posterization, higher = gradual transitions and preserved gradients. |
| Threshold | `threshold` (%) | Increasing Threshold identifies more areas as edges (documented direction). |
| Width | `edge_width` (px) | Stroke thickness. |
| Softness | `softness` (%) | Softness of the stroke-to-color transition. |
| Opacity | `opacity` (%) | Edge stroke opacity. |
| Edge Enhancement | `edge_enhancement` (%) | Positive sharpens (warps toward edges), negative spreads (warps away). |
| Edge Black Level | `edge_black_level` (%) | Black level of the Edges view (0 = black strokes on white, 100 = white on black). |
| Edge Contrast | `edge_contrast` (%) | Contrast of the grayscale edge representation. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| render | enum | "Fill & Edges" | Fill & Edges, Fill, Edges | Which operations to show: Fill (quantized smooth fills only), Edges (edge stroke drawing only) or Fill & Edges (both). |
| detail_radius | float | 8 | 1..64 (px) | Radius of the bilateral-style smoothing blur that removes detail before edge detection. |
| detail_threshold | float | 50 | 0..100 (%) | Selects which areas are blurred by the full amount vs. preserved: lower values preserve more fine detail, higher values give a simpler cartoon-like result. |
| shading_steps | int | 5 | 1..32 | Number of luminance (shading) quantization levels used by the Fill stage. |
| shading_smoothness | float | 35 | 0..100 (%) | Smoothness of transitions between posterized luminance levels; 0 is crisp posterization, higher values blend gradually and preserve gradients. |
| threshold | float | 50 | 0..100 (%) | How different pixels must be to count as an edge; increasing Threshold marks more areas as edges (higher sensitivity). |
| edge_width | float | 2 | 0..20 (px) | Thickness of the stroke added along edges. |
| softness | float | 50 | 0..100 (%) | Softness of the transition between an edge stroke and the surrounding colors. |
| opacity | float | 100 | 0..100 (%) | Opacity of the edge strokes. |
| edge_enhancement | float | 0 | -100..100 (%) | Sharpens edges (positive, warps pixels toward edges) or spreads edges (negative, warps away from edges). |
| edge_black_level | float | 0 | 0..100 (%) | Black level of the Edges-only view: 0 renders black strokes on white, 50 gray, 100 white strokes on black. |
| edge_contrast | float | 100 | 0..400 (%) | Contrast of the grayscale edge representation in the Edges view. |

## Presets

- **subtle_cartoon**: Light simplification with soft, semi-transparent outlines.
- **bold_cartoon**: Strong smoothing, few shading levels and thick black outlines.
- **fills_only**: Flat posterized fills without any edge strokes.
- **sketch_edges**: Black sketch strokes on white, Edges-only view.
- **ink_outline**: Minimal shading with heavy, crisp ink outlines and edge sharpening.
- **chalk_edges**: White chalk-like edge strokes on a dark background, Edges-only view.

## Formulas (clean-room, deterministic)

All math runs on normalized premultiplied RGBA (0..1). Let `L(c) = 0.2126*r + 0.7152*g + 0.0722*b` (Rec. 709 luma).

- **Pass `ct_base` (edge analysis):** central differences of the premultiplied luminance at the 4 neighbours: `gx = 0.5*(L(x+1,y) - L(x-1,y))`, `gy = 0.5*(L(x,y+1) - L(x,y-1))`, edge magnitude `em = hypot(gx, gy)`. Stored as r = em, g = gx, b = gy, a = source alpha.
- **Pass `ct_smooth` (detail-adaptive bilateral):** with `thr = detail_threshold/100`, strong-detail factor `det = clamp(em/0.25, 0, 1)`, effective radius `reff = detail_radius * clamp(1 - 0.7*det, 0.3, 1.0)` (blur radius is reduced at edges/prominent detail, as documented) and grid step `s = 0.6*reff`. A 9-tap (3x3) bilinear grid at offsets `(i*s, j*s)`, i,j in {-1,0,1}, is averaged with weight `w = exp(-0.5*(d/sigr)^2) * exp(-0.7*(i^2+j^2))`, where `d = |r-sr| + |g-sg| + |b-sb| + 0.5*|a-sa|` is the premultiplied RGBA L1 colour distance and `sigr = mix(0.035, 0.45, thr)`. Lower Detail Threshold gives a tight range kernel that preserves detail; higher threshold widens tolerance for simpler, flatter cartoon shading.
- **Pass `ct_fill` (Fill / shading quantization):** the smoothed premultiplied colour is un-premultiplied to straight RGB, `l = L(rgb)`, `n = max(round(shading_steps), 1)`. For n > 1: `p = l*(n-1)`, `frac = fract(p)`, hard step `h = smoothstep(0.44, 0.56, frac)`, effective smoothness `seff = clamp((shading_smoothness/100) * (1 + 0.5*(1 - clamp(em/0.12, 0, 1))), 0, 1)` (already-smooth areas get up to 1.5x smoothness so gradients survive unless Shading Smoothness is low), `f = mix(h, frac, seff)`, quantized luminance `q = (floor(p) + f)/(n-1)`. For n = 1, `q = 0.5`. RGB is scaled to the new luminance: `rgb' = clamp(rgb * q / max(l, 0.0001), 0, 1)`, preserving hue while posterizing shading. Output is re-premultiplied and stored in r,g,b,a.
- **Pass `ct_edge` (Edges):** edge sensitivity grows with Threshold: cut `T = mix(0.16, 0.012, threshold/100)`, span `S = mix(0.10, 0.035, threshold/100)`, per-pixel edge score `e = smoothstep(T, T+S, em)` (larger Threshold finds more edge areas, matching the documented wording). Width `W` sets stroke half-radius `rad = W/2`; if `rad > 0.05` a 9-tap bilinear grid of `ct_base` at offsets `i*j*0.7*rad` (i,j in {-1,0,1}) takes the maximum of `e * (1 - 0.35*clamp(hypot(i,j)/sqrt(2),0,1))`; for zero width only the centre pixel is used. Softness `sf = softness/100` sets stroke = `smoothstep(mix(0.85, 0.05, sf), 1, field)`, so softness widens the transition from hard stroke to background colour.
- **Final shader (Edge Enhancement + composition):** gradient unit vector `(ux,uy) = (gx,gy)/em`, warp amplitude `a = (edge_enhancement/100) * 2.5 * clamp(em/0.25, 0, 1)` pixels, warp offset `(wx,wy) = (ux*a, uy*a)`. Positive Edge Enhancement samples the fill/stroke buffers shifted along the gradient (toward edges: sharpening); negative shifts the opposite way (spreading). Fill and stroke are sampled bilinearly at the warped coordinate. Stroke alpha `stk = clamp(stroke * opacity/100, 0, 1)`.
  - `Fill`: output RGB = quantized fill colour.
  - `Edges`: `gray = mix(1 - stk, stk, edge_black_level/100)` (0 = black strokes on white; 50 = mid gray background and strokes; 100 = white strokes on black), then `gray' = clamp((gray - 0.5) * (edge_contrast/100) + 0.5, 0, 1)`; output RGB = (gray', gray', gray').
  - `Fill & Edges`: output RGB = fill * (1 - stk) (black strokes composited over the fill with stroke opacity).

## Alpha, colour and defaults

- Output is RGBA8 premultiplied at source dimensions (`formats: ["rgba8"]`, `dimensions: "same"`). After Effects does not document Cartoon's alpha handling; NinoCut preserves the source alpha unchanged (output alpha = source alpha) and applies the effect to premultiplied colour; colours are clamped to 0..1 before premultiplication. The Edges view is therefore masked by source alpha.
- Colour values are processed in the plugin's normalized working space without an extra linearisation transform, matching the other MainFX plugins.
- Defaults and ranges are clean-room choices (AE documents none of them): Render = Fill & Edges, Detail Radius = 8 px, Detail Threshold = 50%, Shading Steps = 5, Shading Smoothness = 35%, Threshold = 50%, Width = 2 px, Softness = 50%, Opacity = 100%, Edge Enhancement = 0, Edge Black Level = 0%, Edge Contrast = 100%.

## Caps, approximations and performance

- Bilateral smoothing is capped at 9 bilinear taps in a 3x3 grid (full 2D kernel up to roughly 2*reff pixels across) instead of an exhaustive disk kernel; edges at very large radius use sparse sampling.
- The edge stroke pass is a 9-tap dilation with bilinear pass sampling; softness is a smoothstep on the resulting field, not an exact Potts/line-process stroke model.
- Luminance quantization scales RGB proportionally to preserve hue rather than quantizing hue/chroma independently; a single Shading Steps value drives all luminance bands.
- Edge Enhancement only displaces coordinates where the local gradient is non-zero and scales with local edge strength; flat regions are unchanged.
- Fuel budget: 4 passes/shader; typical cost is about 22 bilinear sample positions per pixel (4 in `ct_base`, 9 in `ct_smooth`, 9 in `ct_edge`, plus a few pass lookups in the shader), well inside the 200M fuel/frame budget. All presets and the default render are verified at 64x64.
- Temporal coherence arises naturally from the deterministic local spatial operators (no per-frame randomness or noise).

## Inputs / outputs

- Inputs: implicit `source` only (no extra inputs).
- Output: `rgba8`, same dimensions as the source.
