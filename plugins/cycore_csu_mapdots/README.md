# CSU MapDots

NinoCut MainFX clean-room effect `com.themikudev.mainfx.cycore_csu_mapdots` (Cycore Systems CFX Sphere Utilities CSU MapDots approximation, slug `cycore_csu_mapdots`, type effect).

## Clean-room note

CSU MapDots is part of Cycore Systems' CFX Sphere Utilities 1.3.3 (standalone CycoreFX bundle, distinct from the CycoreFX HD CC effects bundled with After Effects). The public manual describes it as generating a pattern of evenly distributed dots on a spherical (equirectangular) map, for use as a dotted spherical map with CC Sphere or as a 3D texture. Sphere Utilities works in angular coordinates covering 360° horizontally and 180° vertically and recommends a 2:1 map aspect. The documented controls are Density, Size, Color, Opacity and Composite with Original; the manual gives no overview, defaults, ranges, units, distribution algorithm or resampling details. Every algorithm, constant, range, default and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behavior

- **Sphere mapping**: pixel centers map to equirectangular coordinates `lon = ((x+0.5)/width*2 - 1)*pi` (-π..π) and `lat = (0.5 - (y+0.5)/height)*pi` (+π/2 at the top to -π/2 at the bottom), then to the unit sphere vector `p = (cos(lat)cos(lon), sin(lat), cos(lat)sin(lon))`. A 2:1 map gives even angular resolution; other aspect ratios still work with the same longitude/latitude mapping.
- **Equal-area dot centers**: with `R = clamp(round(density), 2, 48)` latitude rings, ring `i` (0 = northmost, `i = 0..R-1`) has `sin(lat_i) = 1 - (2i+1)/R`, so rings have equal spacing in `sin(lat)` and therefore equal-area bands. Ring `i` holds `n_i = max(1, round(pi*R*cos(lat_i)))` dots at longitudes `lon_k = (i odd ? 0.5 : 0)*dlon + k*dlon` with `dlon = 2*pi/n_i`: odd rings are staggered half a step. Near the equator the dot cells measure about `2/R` radians in both latitude and longitude arc, so cells are near-square on the sphere. Total dot count is about `2.467*R^2` (355 at R=12, 5686 at R=48).
- **Nearest-dot evaluation (no loop over dots)**: a pixel's continuous ring index is `ic = ((1 - sin(lat_p))*R - 1)*0.5`; `i0 = floor(ic + 0.5)`. Only rings `i0-1, i0, i0+1` inside `0..R-1` are tested (3 constant candidates). For each candidate ring, the nearest staggered longitude dot is `k = round((lon - offset)/dlon)`, giving dot unit vector `q`; the angular distance is `theta = 2*asin(clamp(|p-q|/2, 0, 1))`; ring coverage is `1 - smoothstep(max(rad-aa, 0.0001), rad+aa, theta)` when `theta < rad+aa`, else 0. Pixel coverage is the maximum over the 3 candidates (dots cannot overlap at the allowed sizes).
- **Size and antialiasing**: dot angular radius `rad = (size/100) * 0.95 / R` radians. Size 100% gives diameter `1.9/R`, slightly under the `2/R` cell spacing, so dots nearly touch but never overlap; the 0.95 margin leaves a gap. Angular AA width `aa = max(0.75 * max((2*pi/width)*cos(lat_p), pi/height), 0.0005)` follows the local longitude/latitude pixel footprint. Dots are true angular circles on the sphere, so on an equirectangular map they appear horizontally stretched toward the poles (the expected spherical-map look). There are no dots at the exact poles; the polar caps beyond the outer ring centers stay empty, as in a latitude-ring lattice.
- **Color, opacity and compositing**: dot layer alpha `dot_a = coverage * opacity/100 * color_alpha`; dot RGB is premultiplied `color_rgb * dot_a`. With `composite_with_original = true`, dots composite over the source using premultiplied over: `out = dot_rgb + src_premul*(1 - dot_a)`, `alpha = dot_a + src_alpha*(1 - dot_a)`. With `composite_with_original = false`, output is only the premultiplied dot layer over transparent black (`dot_rgb, dot_a`); gaps are `0,0,0,0`.
- **Early-outs**: if `opacity * color_alpha <= 0.0001`, no trig or candidate work runs and the shader returns source unchanged (composite on) or transparent black (composite off). Zero coverage at a pixel similarly leaves the default. `density` is clamped 2..48 and `size` 1..100.
- **Determinism**: pure per-pixel function of x, y, width, height and parameters; no state, clock, source taps for the dot pattern (source is read only as the already-loaded center pixel when compositing), and no lookup tables. The candidate loop has exactly 3 constant iterations.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `density` | int | `12` | 2..48 | Pattern | Number of equal-area latitude rings; equator holds round(π·density) dots, total ≈ 2.467·density². |
| `size` | float | `35` | 1..100 % | Pattern | Dot angular radius = (size/100)·0.95/density radians; 100% gives near-touching dots without overlap. |
| `color` | color | `"#ffffff"` | color (alpha optional) | Pattern | Dot color; alpha multiplies Opacity. |
| `opacity` | float | `100` | 0..100 % | Pattern | Dot opacity; 0% early-outs with no trig. |
| `composite_with_original` | bool | `true` | true/false | Output | On = dots over source; off = premultiplied dots only over transparent black. |

## Presets

| Preset | Description |
| --- | --- |
| `white_dots_on_source` | Default: Density 12, Size 35%, white, 100% opacity, composited over source. |
| `dots_only_white` | Density 12, Size 35%, white, 100% opacity, dots only over transparency. |
| `cyan_dense_field` | Density 24, Size 28%, #4de8ff, 90% opacity, composited over source. |
| `amber_sparse` | Density 6, Size 45%, #ff9a3c, 100% opacity, composited over source. |
| `cream_transparent` | Density 16, Size 30%, #ffe9b0, 50% opacity, dots only over transparency. |
| `mint_fine_lattice` | Density 36, Size 22%, #a8ffcf, 85% opacity, dots only over transparency. |

## Inputs and output

Implicit `source` only (used as the base image when Composite with Original is on; not sampled for the pattern); no extra inputs. Output is `rgba8`, dimensions `same`, premultiplied RGBA. Intended for 2:1 equirectangular maps (for example 2048×1024 or 4000×2000) for CC Sphere-style workflows, and works on any frame size.

## Approximations, caps and fuel

- **Distribution approximation**: the manual states only that dots are evenly distributed on a spherical map. This port uses equal-area latitude bands (uniform in sin(lat)) with `round(pi*R*cos(lat))` staggered dots per ring, giving near-square cells on the sphere. It is not a Fibonacci/golden-spiral lattice, Poisson-disk sampling or the vendor's undisclosed distribution; the exact dot count, ring positions, staggering and near-polar layout are clean-room choices.
- **Density units**: the manual lists Density without units or range. Here Density is an integer ring count 2..48 (default 12), so dot count grows roughly quadratically (~355 dots at 12, ~5686 at 48). Larger density means smaller, more numerous dots.
- **Size units**: Size is a percentage 1..100% of half the local cell spacing (0.95/R radians at 100%), capped so dots do not overlap; the manual gives no units or range. Dots are angular circles on the sphere and therefore stretch horizontally near the poles on an equirectangular projection. Values near 100% can nearly touch adjacent dots.
- **Opacity / compositing**: Opacity is 0..100%. Composite with Original off outputs dots over transparent black (premultiplied RGBA) rather than an opaque background, so the result can be used directly as a separate dotted map/layer. The manual does not specify background alpha when compositing is off.
- **No color management / 32 bpc**: Sphere Utilities is documented as 32 bpc-capable and Multi-Frame Rendering-capable; this NinoCut port is deterministic RGBA8 only (`rgba8`, same dimensions) and applies no color-space conversion.
- **Fuel**: per pixel with visible dots: 1 longitude/latitude conversion + 3 constant ring candidates (each: sin/cos of ring center, one nearest-longitude rounding, one spherical chord/asin, one smoothstep), plus the already-loaded center source pixel when compositing. Zero input taps for the pattern, zero loops over dots, no state. Early-out with zero trig when `opacity*color_alpha <= 0.0001`, and zero extra work when coverage is 0. Low, bounded cost at any frame size within host limits.
- **SDK**: built with NinoCut plugin SDK 1.8.0.
