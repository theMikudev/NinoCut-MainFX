# CSU Mappit

NinoCut MainFX clean-room effect `com.themikudev.mainfx.cycore_csu_mappit` (Cycore Systems CFX Sphere Utilities 1.3.3 CSU Mappit approximation, slug `cycore_csu_mappit`, type effect).

## Clean-room note

CSU Mappit is part of Cycore Systems' CFX Sphere Utilities 1.3.3 (standalone CycoreFX bundle, distinct from the CycoreFX HD CC effects bundled with After Effects). The public 1.3 manual says Mappit places or animates a user-selected layer on a spherical (equirectangular, 2:1 recommended) map between angular Start and End Points; the manual's example animates an airplane flying Melbourne to Los Angeles across the date line. Documented controls: Layer, Start Point and End Point, Layer Placement (Stretch, Tile, Solo), Travel (animatable, example 0 to 100), Size (Degrees) as vertical angular height, Spherical Filtering (pre-filter for constant map resolution near the poles or when scaled down), Opacity (0-100%) and Composite with Original. The manual gives qualitative behaviour only — no algorithms, default values, ranges, resampling or pre-filter details. Every formula, constant, range, default and preset here is an original clean-room choice; no vendor code, presets or assets were used.

## Behaviour

- **Extra input**: `layer` (role image, optional; pass with `--effect-input layer=<image>`). Its pixel dimensions set aspect = width/height; the angular width of one layer instance is `size * aspect`, its angular height is `size` degrees. If the input is omitted, the effect passes the source through (composite on) or writes transparent black (composite off).
- **Arc basis**: `start_point` / `end_point` are `[longitude, latitude]` degrees mapped to unit vectors S and E on the sphere. `N = normalize(S x E)`, `Omega = atan2(|S x E|, S.E)`, `e2 = N x S` (tangent at S toward E), total arc `Omega_deg = degrees(Omega)`. Coincident or antipodal endpoints (`|S x E| < 1e-5`) produce no layer. Each output pixel centre maps to `lon = ((x+0.5)/width*2-1)*180`, `lat = (0.5-(y+0.5)/height)*90` degrees and unit vector P, so the equirectangular date-line seam and poles need no special casing.
- **Solo**: one instance centred at T = slerp(S, E, travel) = `cos(travel*Omega)*S + sin(travel*Omega)*e2` (travel is a fraction, so -100..200% works and positions the patch before S or past E). Local east tangent `e = normalize((-Tz, 0, Tx))` (fallback (1,0,0) at the poles), north tangent `n = e x T`. Local angular coordinates `u = atan2(P.e, P.T)`, `v = atan2(P.n, P.T)` in degrees. Hit when `P.T > 1e-4` (front hemisphere), `|u| <= size*aspect/2` and `|v| <= size/2`; then `tx = u/(size*aspect) + 0.5`, `ty = 0.5 - v/size`. Travel 0% centres the layer on Start Point, 100% on End Point.
- **Stretch**: great-circle coordinates `beta = degrees(asin(clamp(P.N,-1,1)))` (signed angular offset perpendicular to the arc) and `alpha = degrees(atan2(P.e2, P.S))` (along the arc from S toward E). Early-out when `|P.N| > sin(radians(size/2))`. The layer spans the full arc length `Omega_deg` anchored at `s0 = travel*Omega_deg`: hit when `(alpha - s0)/Omega_deg` is in `[0,1]`, then `tx = (alpha - s0)/Omega_deg`, `ty = 0.5 - beta/size`. Travel 0% stretches the layer exactly from Start to End; larger values slide it toward and past End (up to 200% = fully past End).
- **Tile**: same `beta` early-out, plus `alpha` must lie in `[0, Omega_deg]` (the pattern is cut off at Start and End Points). Each repetition has angular width `size*aspect`; `tx = fract(alpha/(size*aspect) - travel)`, `ty = 0.5 - beta/size`. Travel 100% shifts the tiling by exactly one repetition toward End and therefore matches 0%.
- **Sampling (nearest only)**: `px = tx*layer_width - 0.5`, `py = ty*layer_height - 0.5`; filter 0 (nearest) always. Wrap is repeat (wrap 1) in Tile mode so a tile boundary wraps into the neighbouring repetition, and clamp (wrap 0) in Solo/Stretch. Without filtering this is 1 tap per pixel.
- **Spherical Filtering**: estimates the layer-texel footprint of one map pixel: `fx = lon_step * layer_width / Ldeg`, `fy = lat_step * layer_height / size`, footprint `= max(fx, fy)` where `lon_step = (360/width)*max(cos(lat), 0.001)`, `lat_step = 180/height`, and `Ldeg` is `size*aspect` for Solo/Tile or `Omega_deg` for Stretch. When enabled and footprint > 0.75 texels (layer minified, or near the poles where longitude pixels shrink), the result is a 5-tap nearest cross at radius `clamp(footprint*0.5, 0.5, 3)` texels: 0.36 x centre + 0.16 x (left, right, up, down). Otherwise it is a single nearest tap.
- **Compositing**: sampled layer is premultiplied; `la = layer_alpha * opacity/100`, layer RGB scaled by `opacity/100`. Composite on: `out = layer + src*(1-la)`, `alpha = la + src_a*(1-la)`. Off: the placed layer alone over transparent black. Early-outs: opacity 0, missing/empty layer, degenerate endpoints, pixel outside the patch (Solo) or beyond half the layer height from the arc (Tile/Stretch), or zero layer alpha, leave the defaults (source or transparent black).
- **Parameters**: `start_point`, `end_point`, `layer_placement`, `travel`, `size`, `spherical_filtering`, `opacity`, `composite_with_original` plus input `layer`. Animatable: endpoints, travel, size, opacity. RGBA8 only, same dimensions.
- **Limitations / approximation**: Solo uses a tangent-plane rectangle (like a small rotated lat/lon patch) so very large sizes (> 90 deg) stretch slightly toward the corners; Tile/Stretch use great-circle angular coordinates; both are clean-room interpretations of qualitative manual wording. Spherical Filtering is a compact 5-tap cross average, not a mip chain or anisotropic "advanced pre-filter"; no 32 bpc float output. Manual says the selected layer should normally be hidden in the timeline; here it is passed explicitly as the `layer` input.

## Fuel

Per pixel: lon/lat trig and one dot product for the early-out; placed pixels take 1 nearest layer tap (4 input calls for RGBA), or 5 unique nearest taps (20 input calls) only when Spherical Filtering is on and the footprint exceeds 0.75 texels. Outside the placed region: zero layer taps. No texel loops, no passes, no state, deterministic RGBA8, SDK 1.8.0.

## Presets

| Preset | Placement | Travel | Size | Filtering | Opacity | Composite |
| --- | --- | --- | --- | --- | --- | --- |
| `solo_at_start` | Solo | 0% | 20 deg | off | 100% | on |
| `solo_midway_filtered` | Solo | 50% | 30 deg | on | 100% | on |
| `solo_arrival_layer_only` | Solo | 100% | 28 deg | off | 100% | off |
| `stretch_route_banner` | Stretch | 0% | 24 deg | off | 100% | on |
| `stretch_glide_past_end` | Stretch | 115% | 18 deg | on | 90% | on |
| `tile_loop_panels` | Tile | 0% | 12 deg | on | 100% | on |
| `tile_half_shift` | Tile | 50% | 12 deg | off | 85% | on |
| `translucent_stretch` | Stretch | 25% | 32 deg | on | 60% | on |

All presets use Start [144.96, -37.81] (Melbourne) and End [-118.24, 34.05] (Los Angeles).
