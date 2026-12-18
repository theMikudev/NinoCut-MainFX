# CC Pixel Polly

NinoCut MainFX effect `com.themikudev.mainfx.cc_pixel_polly`. Clean-room 1:1 remake of the documented Adobe After Effects 27.0.1 / CycoreFX HD **CC Pixel Polly** simulation effect, based only on the public research notes in `research/parts/native_cc-03.md`; no vendor source code was used. Where the documentation lacks formulas, defaults and numeric ranges, this implementation uses the explicit clean-room model below.

CC Pixel Polly breaks the source layer into a grid of shards (polygons or squares, textured or flat-coloured) that fly apart from a Force Center under Force, Gravity and Spinning, with Direction Randomness and Speed Randomness.

## Behavior and formulas (explicit NinoCut definition)

- **Grid:** shards are anchored at the centres of cells of size Grid Spacing (px): centre = (floor(x/spacing)+0.5)*spacing. Grid Spacing is an initial, non-animatable setting.
- **Time:** t = (frame + 1) / fps (all speed settings take effect from the first frame, as documented).
- **Radial flight:** for each cell, dir = unit vector from Force Center to the cell centre, rotated by (hash-0.5)*2*pi*Direction Randomness. Radial factor rf = 0.6 + 0.8*clamp(distance/diagonal, 0, 1); per-shard speed multiplier spd = mix(1, 0.35 + 1.3*hash, Speed Randomness). Displacement = dir * (Force*180*t + max(-Force,0)*90*t^2) * rf * spd. Positive Force flies outward; negative Force pulls shards inward first and then lets them burst outward (clean-room approximation of the documented implode-before-flying behaviour).
- **Gravity:** adds (0, Gravity*45*t^2*(speed variation)) downward; negative values lift shards.
- **Spinning:** shard angle = radians(Spinning) * t * signed hash-based spin rate (degrees per second; 0 = no rotation). Polygon shards also get a random initial orientation.
- **Shapes:** Square shards are squares of side ~0.94*Grid Spacing. Polygon shards are regular 3-, 4-, 5- or 6-sided polygons (chosen by cell hash) inscribed in a circle of radius ~0.47*Grid Spacing. Each shard is slightly smaller than its cell so gaps appear as shards separate.
- **Inverse mapping:** per pixel, 4 fixed-point iterations invert the radial displacement field to locate the source cell; then a 2x2 candidate set of cells is tested for coverage, so shards can cross cell boundaries and fly into or out of frame.
- **Object modes:** `Textured Polygon` / `Textured Square` sample the source at the inverse-rotated local coordinate (1 bilinear tap); `Polygon` / `Square` use the source colour sampled at the shard's cell centre as a flat colour map (1 bilinear tap).
- **Enable Depth Sort (Best Quality Only):** clean-room approximation: a per-shard pseudo-depth z = hash scales shard size by 0.78 + 0.44*z and, among covering candidates, keeps the shard with the largest z (nearest). NinoCut has a single quality level, so the flag is always available.
- **Alpha:** input and output are premultiplied RGBA. Textured shards carry the source's premultiplied RGBA; untextured shards carry the source colour at the cell centre. Pixels not covered by any shard are transparent black. Alpha is not otherwise modified.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| force | float | 1.5 | -10..10 (x) | Launch speed from Force Center; negative = implode then fly outward. |
| gravity | float | 1 | -10..10 (x) | Downward acceleration; negative = rise. |
| spinning | float | 120 | -1440..1440 (deg/s) | Shard spin rate; 0 = no rotation. |
| force_center | vec2 | [0.5, 0.5] | normalized vec2 (0..1 = layer) | Explosion focal point. |
| direction_randomness | float | 25 | 0..100 (percent) | Direction jitter; 0 = uniform radial, 100 = chaotic. |
| speed_randomness | float | 35 | 0..100 (percent) | Per-shard speed variation. |
| grid_spacing | float | 40 | 4..256 (px) | Grid size in pixels; non-animatable initial setting. |
| object | enum | Polygon | Polygon, Textured Polygon, Square, Textured Square | Shard type: flat colour map or textured. |
| enable_depth_sort | bool | false | bool | Pseudo-depth size scaling and nearest-z selection among candidates. |

## Presets

| Name | Summary |
| --- | --- |
| shatter_polygon | Flat-coloured polygon shards flung from the centre. |
| textured_squares | Textured square shards with fast spin and stronger gravity. |
| implosion | Negative Force pulls inward then bursts outward with reverse spin. |
| heavy_gravity | Textured polygons falling rapidly with chaotic flight. |
| depth_sorted_prism | Depth-sorted textured squares with high force and spin. |
| frozen_facets | Static mosaic of flat-coloured polygon shards. |

## Limits and approximations

- Documented defaults, numeric ranges and keyframability are not published; defaults (Force 1.5, Gravity 1.0, Spinning 120 deg/s, Force Center 0.5/0.5, Direction Randomness 25%, Speed Randomness 35%, Grid Spacing 40 px, Object Polygon, Depth Sort off) and ranges are clean-room choices. Grid Spacing and Object are non-animatable; Enable Depth Sort is a static bool.
- Closed-form motion is evaluated per pixel with no simulation state: shards do not collide or bounce, and depth sort compares at most the 4 neighbouring candidate cells rather than a full z-buffer.
- Per-pixel cost is bounded: 4 inverse iterations + 4 candidate cells + at most 1 bilinear source tap, well within the 200M/frame fuel budget.
- Tested at 64x64 for the default and every preset.

## Build
`Build.exe --dir plugins\cc_pixel_polly --check --json` then `Build.exe --dir plugins\cc_pixel_polly --json`. License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
