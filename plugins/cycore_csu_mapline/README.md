# CSU MapLine

NinoCut MainFX clean-room effect `com.themikudev.mainfx.cycore_csu_mapline` (Cycore Systems CFX Sphere Utilities 1.3.3 CSU MapLine approximation, slug `cycore_csu_mapline`, type effect).

## Clean-room note

CSU MapLine is part of Cycore Systems' CFX Sphere Utilities 1.3.3 (standalone CycoreFX bundle, distinct from the CycoreFX HD CC effects bundled with After Effects). The public 1.3 manual describes drawing or animating lines on spherical (equirectangular, recommended 2:1) maps in an angular coordinate system (360 deg horizontal, 180 deg vertical): Start and End Points place the line, Thickness (Degrees), Color, Hardness (100% hardest, 0% softest), Opacity, Start At % / End At % (animatable; values may cross), Line Caps (Butt, Projecting, Round), dash Length (Degrees), Gap % (50 = equal dash and gap), Phase (% of Length; 0 same as 100) and Composite with Original. The manual publishes no defaults, ranges, rasterisation, resampling or exact cap formulas. Every formula, constant, range, default and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behaviour

- **Sphere mapping**: pixel centres map to `lon = ((x+0.5)/width*2 - 1)*180` degrees and `lat = (0.5 - (y+0.5)/height)*90` degrees, then to the unit vector `P = (cos(lat)cos(lon), sin(lat), cos(lat)sin(lon))`. Endpoints come from `start_point` and `end_point` as `[longitude, latitude]` degrees and become unit vectors S and E. A 2:1 map gives even angular resolution; other aspects still use the same mapping.
- **Great-circle arc**: `N = normalize(S x E)`, `Omega = atan2(|S x E|, S.E)`, tangent at S toward E is `e2 = N x S`; E lies at angle Omega from S along the great circle. If `|S x E| < 1e-5` (coincident or antipodal endpoints) no line is drawn. Because everything is vector geometry on the sphere, an arc crossing the date line (e.g. Melbourne to Los Angeles) is drawn continuously on both sides of the equirectangular map.
- **Per-pixel evaluation**: `pdn = P.N` is the sine of the angular distance to the great-circle plane. Early-out when `|pdn| >= sin(half + 0.5 deg)`, where `half = clamp(thickness, 0.05, 30)/2`: the body, projecting caps and round caps all stay within `half` of the plane. Otherwise the perpendicular angular distance is `delta = degrees(asin(|pdn|))` and the along-arc angular coordinate from S toward E is `s = degrees(atan2(P.e2, P.S))` (signed; negative before S, greater than `Omega_deg` past E).
- **Drawn segment**: `lo = min(start_at, end_at)/100 * Omega_deg`, `hi = max(...)*Omega_deg`. Crossed values (End At before Start At or vice versa) draw the segment between the two percentages. Animate `start_at`/`end_at` to draw the line on.
- **Caps**: Butt Cap covers `s in [lo, hi]` with distance `delta`. Projecting Cap covers `s in [lo - half, hi + half]` with distance `delta` (a square extension of half the thickness at each end). Round Cap covers the body plus, for `s < lo` or `s > hi`, any pixel whose spherical distance `acos(P.C)` to the cap centre `C = cos(a)*S + sin(a)*e2` (a = lo or hi in radians) is within `half` — a round cap of radius half the thickness.
- **Hardness and anti-aliasing**: edge width `edge = min(max(half*(1 - hardness/100), 0.75 * max((360/width)*cos(lat), 180/height)), half)` degrees; coverage is `1 - smoothstep(half - edge, half, dist)` when `dist < half`. Hardness 100% leaves only the anti-aliasing ramp; Hardness 0% feathers linearly from the line centre to its edge.
- **Dashes**: with `dash_length > 0` (degrees, max 90), `u = mod(s - phase/100 * dash_length, dash_length)`; the pixel is on a dash when `u < dash_length * (1 - gap/100)`. Length includes the gap (Gap 50% = equal dash and gap); the pattern is anchored at Start Point, repeats over the whole arc and continues through cap regions. Gap is clamped to 95% so dashes never vanish completely. Phase 100% equals Phase 0%.
- **Colour and compositing**: layer alpha `la = coverage * opacity/100 * color_alpha`, layer RGB `= color_rgb * la` (premultiplied). With `composite_with_original = true`: `out = layer + src*(1 - la)`, `alpha = la + src_a*(1 - la)`. With it off: only the premultiplied line over transparent black. Early-outs: zero opacity/colour alpha, degenerate endpoints, or pixels outside the great-circle slab leave the source untouched (composite on) or transparent black (off).
- **Parameters**: 13 params as listed in `marketplace.json`; vec2 endpoints, thickness, colour, hardness, opacity, start_at, end_at, dash_length, gap and phase are animatable; line_caps and composite_with_original are not. No extra inputs. RGBA8 only, same dimensions.
- **Limitations / approximation**: the manual does not state default values, ranges or exact rasterisation, so the projecting cap extension (half thickness), round cap radius (half thickness), dash anchoring, feather shape, defaults, ranges and presets are original choices. Output is RGBA8 (no 32 bpc float). Endpoint coincident/antipodal pairs draw nothing.

## Fuel

Zero source-image taps for line geometry; only the implicit centre pixel is read for compositing. Per pixel: one lon/lat trig pair, dot product with the great-circle normal, and an early-out when farther than half thickness from the plane. Surviving pixels compute `delta`, the along-arc `s`, dash gating, cap distance and smoothstep coverage. No loops over samples, no passes, no state, deterministic RGBA8, SDK 1.8.0.

## Presets

| Preset | Start [lon,lat] | End [lon,lat] | Thick | Colour | Hardness | Opacity | Start/End % | Caps | Dash / Gap / Phase | Composite |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `flight_path_default` | [144.96, -37.81] | [-118.24, 34.05] | 2.0 | #ffd60a | 85 | 100 | 0 / 100 | Round | solid | on |
| `dotted_equator` | [-170, 0] | [170, 0] | 1.5 | #ffffff | 90 | 100 | 0 / 100 | Round | 5 deg / 60% / 0% | on |
| `meridian_cyan` | [0, -60] | [0, 60] | 3.0 | #4de8ff | 55 | 100 | 0 / 100 | Butt | solid | on |
| `nyc_paris_red` | [-74.0, 40.71] | [2.35, 48.86] | 1.2 | #ff3b30 | 100 | 90 | 0 / 100 | Round | solid | on |
| `dashed_route_gold` | [144.96, -37.81] | [-118.24, 34.05] | 2.5 | #ffd60a | 80 | 100 | 0 / 100 | Projecting | 8 deg / 35% / 25% | on |
| `partial_draw` | [-10, 35] | [40, 55] | 2.0 | #ff9a3c | 85 | 100 | 20 / 80 | Round | solid | on |
| `line_only_layer` | [-120, -25] | [120, 25] | 4.0 | #7cff6b | 100 | 100 | 0 / 100 | Round | solid | off |
