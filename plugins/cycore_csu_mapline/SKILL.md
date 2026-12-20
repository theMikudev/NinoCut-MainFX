---
name: mainfx-cycore-csu-mapline
description: CSU MapLine (cycore_csu_mapline) usage notes for the NinoCut MainFX suite.
---

# CSU MapLine

Use `com.themikudev.mainfx.cycore_csu_mapline` to draw or animate great-circle route lines, arcs, meridians, parallels and dashed paths on an equirectangular spherical map (ideally 2:1, e.g. 2048x1024) for CC Sphere-style workflows or 3D textures.

## Quick use

- Presets: `flight_path_default`, `dotted_equator`, `meridian_cyan`, `nyc_paris_red`, `dashed_route_gold`, `partial_draw`, `line_only_layer`.
- Params: `start_point` / `end_point` (vec2 [lon, lat] degrees), `thickness` (0.05..30 deg, default 2), `color` (#ffd60a), `hardness` (0..100%, default 85), `opacity` (0..100%, default 100), `start_at` / `end_at` (0..100%, defaults 0/100), `line_caps` (`Round Cap`|`Butt Cap`|`Projecting Cap`), `dash_length` (0..90 deg, default 0 = solid), `gap` (0..95%, default 50), `phase` (0..100%, default 0), `composite_with_original` (bool, default true).
- Inputs: implicit `source` only; no extra inputs. Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Sphere mapping: pixel centre -> `lon = ((x+0.5)/width*2-1)*180 deg`, `lat = (0.5-(y+0.5)/height)*90 deg` -> unit vector P. Endpoints become S and E; `N = normalize(S x E)`, `Omega = atan2(|S x E|, S.E)`, tangent `e2 = N x S`. |S x E| = 0 (coincident or antipodal endpoints) draws nothing.
- Per pixel: `pdn = P.N` (sin of angular distance to the great-circle plane). Early-out when `|pdn| >= sin(half + 0.5 deg)` (line body, projecting and round caps all stay within half thickness of the plane). Otherwise `delta = asin(|pdn|)` in degrees and along-arc coordinate `s = atan2(P.e2, P.S)` in degrees from S toward E.
- Segment: `lo = min(start_at, end_at)/100 * Omega_deg`, `hi = max(...)` (crossed values draw the segment between them). Caps: Butt = `s in [lo,hi]`; Projecting = `s in [lo-half, hi+half]` with perpendicular distance `delta`; Round = body plus spherical distance `acos(P.C)` <= half to cap centre `C = cos(endpoint)*S + sin(endpoint)*e2` for `s < lo` or `s > hi`.
- Coverage: `dist < half` -> `1 - smoothstep(half - edge, half, dist)`, `edge = min(max(half*(1-hardness/100), 0.75*max(360/width*cos(lat), 180/height)), half)`. Hardness 100% = anti-aliased hard edge; 0% = feather from centre.
- Dashes: when `dash_length > 0`, `u = mod(s - phase/100*dash_length, dash_length)` must be `< dash_length*(1 - gap/100)`. Anchored at S, repeats across the whole arc including caps area; gap is clamped to 95%.
- Output: line layer `la = coverage * opacity/100 * color_alpha`, premultiplied `color_rgb * la`. Composite on: `out = layer + src*(1-la)`; off: layer alone over transparent black. Early-outs: zero opacity/colour alpha, degenerate endpoints, outside perpendicular slab.
- Clean-room approximation: the manual names Start/End Points, Color, Thickness (Degrees), Hardness, Opacity, Start At %/End At %, Line Caps (Butt/Projecting/Round), dash Length (Degrees), Gap %, Phase, Composite with Original, but publishes no defaults, ranges, rasteriser or cap-extension formula. Projecting extension = half thickness, round radius = half thickness, dash anchoring at Start Point, vector great-circle geometry, all defaults/ranges/presets are original. RGBA8 only, no 32 bpc; cap shapes use the local spherical metric.
- Fuel: zero source taps for line geometry (implicit centre pixel only). Per pixel: lon/lat trig + P, dot with N, early-out for most pixels; survivors compute delta, s, caps and coverage. No loops over samples, no passes, no state; deterministic RGBA8, SDK 1.8.0.
