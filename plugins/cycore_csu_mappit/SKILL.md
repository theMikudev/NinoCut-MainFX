---
name: mainfx-cycore-csu-mappit
description: CSU Mappit (cycore_csu_mappit) usage notes for the NinoCut MainFX suite.
---

# CSU Mappit

Use `com.themikudev.mainfx.cycore_csu_mappit` to place or animate a supplied layer (logo, marker, airplane, label, pattern) on an equirectangular spherical map (ideally 2:1, e.g. 2048x1024) between two angular points, for CC Sphere-style workflows or 3D textures. Pass the layer with `--effect-input layer=<image>`.

## Quick use

- Presets: `solo_at_start`, `solo_midway_filtered`, `solo_arrival_layer_only`, `stretch_route_banner`, `stretch_glide_past_end`, `tile_loop_panels`, `tile_half_shift`, `translucent_stretch`.
- Params: `start_point` / `end_point` (vec2 [lon, lat] degrees), `layer_placement` (`Solo`|`Stretch`|`Tile`, default `Solo`), `travel` (-100..200%, default 0), `size` (1..120 deg vertical, default 24), `spherical_filtering` (bool, default false), `opacity` (0..100%, default 100), `composite_with_original` (bool, default true).
- Inputs: implicit `source` plus optional image input `layer` (if omitted/unavailable: passthrough when compositing, transparent black otherwise). Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- Arc basis: endpoints [lon, lat] degrees -> unit vectors S, E; `N = normalize(S x E)`, `Omega = atan2(|S x E|, S.E)`, `e2 = N x S`; coincident/antipodal endpoints (`|S x E| < 1e-5`) do nothing. Layer angular width = `size * aspect`, aspect = layer_width/layer_height.
- Pixel mapping: `lon = ((x+0.5)/width*2-1)*180`, `lat = (0.5-(y+0.5)/height)*90` -> unit vector P. Equirectangular seam/poles handled by vector math.
- **Solo**: T = slerp(S, E, travel) (`cos(t*Omega)*S + sin(t*Omega)*e2`, works for travel -100..200%), local east `e = normalize((-Tz, 0, Tx))` (fallback (1,0,0) at poles), north `n = e x T`. `u = atan2(P.e, P.T)`, `v = atan2(P.n, P.T)` in degrees; hit when `P.T > 0`, `|u| <= size*aspect/2`, `|v| <= size/2`; `tx = u/(size*aspect)+0.5`, `ty = 0.5 - v/size`. Early-out on back hemisphere/outside rectangle.
- **Stretch**: great-circle coords `beta = asin(P.N)` (signed perpendicular, degrees) and `alpha = atan2(P.e2, P.S)` (degrees from S toward E). Early-out when `|P.N| > sin(size/2)`. Span `s0 = travel*Omega`; hit when `(alpha - s0)/Omega in [0,1]`; `tx = (alpha - s0)/Omega`, `ty = 0.5 - beta/size`. Travel 0 spans exactly Start..End; higher values slide toward/past End.
- **Tile**: same `beta` early-out; additionally requires `alpha in [0, Omega]` (cut off at Start and End Points). `tx = fract(alpha/(size*aspect) - travel)`, `ty = 0.5 - beta/size`. Travel 100% shifts exactly one repetition and equals 0%.
- **Sampling (nearest only)**: `px = tx*layer_width - 0.5`, `py = ty*layer_height - 0.5`. Normally 1 nearest tap. With `spherical_filtering` on and footprint `max(lon_step*W/Ldeg, lat_step*H/size) > 0.75` texels (minified or near poles), a 5-tap nearest cross at radius `clamp(footprint/2, 0.5, 3)` with weights 0.36 centre + 0.16 x 4 offsets. Wrap = repeat in Tile mode (tile repetition wraps seamlessly), clamp in Solo/Stretch.
- **Output**: layer sampled premultiplied, scaled by `opacity/100`: `la = layer_a*opacity`, `layer_rgb = sampled_rgb*opacity`. Composite on: `out = layer + src*(1-la)`; off: layer alone over transparent black. Early-outs: opacity 0, layer unavailable/empty, degenerate endpoints, outside patch/slab, zero layer alpha.
- Clean-room approximation: the manual lists Layer, Start/End Point, Layer Placement (Stretch/Tile/Solo), Travel, Size (Degrees), Spherical Filtering, Opacity, Composite with Original and qualitative Travel behaviour, but no algorithms, defaults, ranges, resampling or pre-filter details. This port's slerp Solo patch, arc-length Stretch anchor and one-period Tile shift, tangent-plane rectangle, 5-tap cross pre-filter, ranges, defaults and presets are original; RGBA8 only, no 32 bpc; "advanced pre-filtering" is approximated without mipmaps.
- Fuel: 1 nearest layer tap per pixel normally; 5 unique nearest taps only when Spherical Filtering is on and footprint > 0.75 texels; 0 taps outside the placed region. No loops over texels, no passes, no state; deterministic RGBA8, SDK 1.8.0.
