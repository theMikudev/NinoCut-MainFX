# Bulge

NinoCut MainFX effect `com.themikudev.mainfx.bulge` (After Effects 27.0.1 Distort, catalog `fx-native-bulge`).

Bulge distorts a centered elliptical region so that it appears to bulge toward the viewer (positive Bulge Height) or away from it (negative Bulge Height). Horizontal Radius and Vertical Radius define the distorted area, Taper Radius controls how steep or shallow its sides are, Antialiasing smooths boundary edges, and Pin All Edges keeps the layer border from bulging. Output is `rgba8` with unchanged dimensions; premultiplied RGBA is resampled together (alpha is distorted with RGB).

## Formula (explicit NinoCut definition)
Adobe documents the controls and qualitative behavior but not the internal formula, numeric defaults, ranges, or whether alpha is distorted. NinoCut uses this deterministic inverse-coordinate model (pixel centers at integer coordinates, y down):

- **Region**: the bulge is always centered on the layer midpoint `c = (width/2, height/2)` (After Effects Bulge exposes no center control; selection handles only set the two radii). For output pixel `p`, `u = (p.x - c.x) / Rx`, `v = (p.y - c.y) / Ry`, `r = hypot(u, v)`, with `Rx = max(Horizontal Radius, 0.5)`, `Ry = max(Vertical Radius, 0.5)`. Pixels with `r >= 1` are unchanged.
- **Depth and taper**: `k = clamp(Bulge Height / 100, -0.9, 2)`. `tau = clamp(Taper Radius / max((Rx + Ry) / 2, 1), 0.0005, 1)`. Radial weight `w(r) = 1 - smoothstep(1 - tau, 1, r)`: full strength from the center through radius `1 - tau`, fading smoothly to zero at the ellipse rim. Taper Radius 0 becomes `tau = 0.0005`, i.e. an almost hard, steep edge; larger Taper Radius spreads the transition inward.
- **Radial remap**: radial power `a(r) = 1 + k * w(r)`; source normalized radius `r_s = r ^ a(r)`; scale `q_scale = r_s / r` (defined as 0 at `r < 1e-5`). Source coordinate `q = c + ((p.x - c.x) * q_scale, (p.y - c.y) * q_scale)`.
  - Positive Bulge Height gives `a > 1`, so `r_s < r`: samples move toward the center, magnifying the middle so content bulges toward the viewer.
  - Negative Bulge Height gives `a < 1`, so `r_s > r`: samples move outward, compressing the middle so content pulls away.
- **Pin All Edges**: when on and `r < 1`, with edge margin `M = max(1, 0.25 * min(Rx, Ry))` px:
  `pin(p) = smoothstep(0, M, p.x) * smoothstep(0, M, width - 1 - p.x) * smoothstep(0, M, p.y) * smoothstep(0, M, height - 1 - p.y)`
  and `q = mix(p, q, pin(p))`, so displacement fades to zero over `M` pixels at every layer edge.
- **Antialiasing**: Low takes one bilinear sample at `q`. High takes five bilinear samples with the whole mapping evaluated at `(x, y)`, `(x - 0.25, y - 0.25)`, `(x + 0.25, y - 0.25)`, `(x - 0.25, y + 0.25)`, `(x + 0.25, y + 0.25)` and averages the premultiplied RGBA results (about 5x cost). This reproduces boundary blending without an extra blur pass.
- **Sampling and out-of-bounds**: bilinear, clamped addressing (`wrap = clamp`), coordinates clamped to `[0, width - 1] x [0, height - 1]`. Because `r_s < 1` inside the ellipse, samples never need transparency: pixels beyond the layer edge clamp to the nearest border pixel. Alpha is remapped with RGB (premultiplied), so no color fringing appears.

## Defaults and limits (NinoCut choices)
Adobe does not publish defaults or ranges for Bulge. NinoCut defaults are Horizontal Radius 100 px, Vertical Radius 100 px, Bulge Height 25, Taper Radius 100 px, Antialiasing Low, Pin All Edges off. Manifest ranges: radii 1..4000 px, Bulge Height -100..100, Taper Radius 0..2000 px. The shader additionally caps the effective depth at `k = -0.9` (Bulge Height -100 is evaluated as -90) and `k = 2`. The bulge center is fixed at `(width/2, height/2)`. Output stays within the source layer dimensions; there is no layer growth.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| horizontal_radius | float | 100 | 1..4000 (pixels) | Half-width in pixels of the elliptical bulge region centered on the layer midpoint (full region width is 2 x Horizontal Radius). |
| vertical_radius | float | 100 | 1..4000 (pixels) | Half-height in pixels of the elliptical bulge region centered on the layer midpoint (full region height is 2 x Vertical Radius). |
| bulge_height | float | 25 | -100..100 | Apparent depth: positive values push the bulge toward the viewer (magnify the center), negative values pull it away (pinch). NinoCut maps it to the radial power offset k = clamp(Bulge Height / 100, -0.9, 2). |
| taper_radius | float | 100 | 0..2000 (pixels) | Shallowness of the bulge sides: 0 produces a steep, pronounced bulge; larger values spread the falloff band inward from the ellipse rim over clamp(Taper Radius / mean radius, 0.0005, 1) of the normalized radius. |
| antialiasing | enum | "Low" | Low, High | Low: one bilinear source sample per pixel. High: five bilinear sub-taps (center plus four +/-0.25 px diagonal offsets) with the bulge evaluated at each sub-position and averaged, smoothing the bulge boundary. |
| pin_all_edges | bool | false | bool | When on, displacement fades smoothly to identity near all four layer edges over a margin of min(horizontal_radius, vertical_radius) / 4 px (at least 1 px), preventing the layer border from bulging. |

## Presets
| Preset | Description |
| --- | --- |
| subtle_bulge | Mild rounded bulge on the layer midpoint. |
| fisheye_globe | Strong steep bulge with antialiasing. |
| steep_bubble | Taper Radius 0: steep pronounced bulge edge. |
| pinch_away | Negative Bulge Height pulls the center away from the viewer. |
| pinned_wide | Wide elliptical bulge with all layer edges pinned. |

## Notes and limitations
- Bulge Height 0 is a zero-sample early-out passthrough (no sampling/math). Verified 800x450 passes; 960x540+ still fails because the host pixel loop itself exceeds 200M fuel (even invert fails there). Taper Radius larger than the mean radius behaves like `tau = 1`.
- High antialiasing evaluates five sub-taps per pixel. Verified max square layer at height 25, radii 100: Low AA **288x288 ok, 320x320 fails**; High AA **144x144 ok, 160x160 fails** at 200M host fuel. Full-frame HD (1080p/1080x1080) cannot fit; use Low AA with a smaller padded region or built-in effects.
- There is no center parameter in After Effects Bulge and none here; animate `horizontal_radius`, `vertical_radius`, `bulge_height`, `taper_radius` and `pin_all_edges` with keyframes for breathing/lens-style motion.
- Single pass, at most 5 bilinear taps x 4 channels per pixel, no loops other than the 1-or-5 tap loop.

## Build
`Build.exe --dir plugins\bulge --check --json` then `Build.exe --dir plugins\bulge --json`.
License MIT. Original NinoCut DSL v3 implementation.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1920x1080 = 2,000,000,000). Zero-sample passthroughs now pass full-frame 1920x1080.
- **Verified failures with SDK/CLI 1.8.0:** default (Low AA) and `fisheye_globe` (High AA) at 1920x1080 both exhaust the 2B budget — bilinear source sampling costs more than the scaled 1024 fuel/px (MainFX issues #1/#3, upstream NinoCut issue #20).
- **`bulge_height: 0` is a zero-sample early-out passthrough** (all sampling/math skipped); passes full-frame 1920x1080 under 1.8.0.
- `antialiasing`: `Low` = 1 bilinear sample (4 channel lookups), `High` = 5 sub-taps (~5x sampling).
- SDK 1.7.0 verified maximum square layer for non-zero bulge (height 25, radii 100): **Low AA 288x288 ok; 320x320 fails**; **High AA 144x144 ok; 160x160 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; for large layers/full-frame HD use Low AA with a smaller padded region or approximate with NinoCut built-in effects.
