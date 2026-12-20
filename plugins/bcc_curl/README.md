# BCC+ Curl

Clean-room NinoCut remake of the documented **BCC+ Curl** effect (Boris FX Continuum 2027, category BCC Warp). The vendor page describes an auto-animating warp that generates organic, swirling warp regions which move fluidly through the image, with Warp Type (Curl/Bulge/Spherize), Density, Warp Amplitude, randomizers for amplitude/direction/radius/flow, Radius, Flow Direction/Speed, Random Seed, a Bulge/Spherize Light Group, Chromatic Separation, Edge Mode and Mix with Original. Defaults, ranges and formulas are clean-room choices of this plugin; the control list comes from the research notes.

## Behavior

For each output pixel `(x, y)`:

1. **Cell grid**: `cells = round(Density)` clamped 1..24; `cell = max(width, height) / Density`; pixel grid coordinates `gx = x / cell`, `gy = y / cell`.
2. **Deterministic regions**: the 3x3 neighborhood of the pixel's cell is scanned (9 iterations, `hash2` only, no source lookups). Each cell `(cx, cy)` derives seven pseudo-random values `r1..r7` from two seeded hashes and places a region at `(cx + 0.25 + 0.5 r1 + drift_x, cy + 0.25 + 0.5 r3 + drift_y)`.
3. **Flow**: `fang = FlowBase + (r2 - 0.5) * 2pi * FlowDirectionRandomizer`, `fspd = FlowSpeed * mix(1, 0.25 + 1.5 r6, FlowSpeedRandomizer)`, `drift = 0.45 * sin(fspd * time * 1.6 + 2pi r5)` along `(cos fang, sin fang)`. FlowBase is Right = 0, Left = pi, Up = -pi/2, Down = +pi/2.
4. **Region radius and falloff**: `radCells = max(clamp(Radius% of half short side / cell, 0.03, 2.5) * mix(1, 0.35 + 1.3 r7, RadiusRandomizer), 0.03)`; `q = dist / radCells`; inside (`q < 1`) falling weight `s = smoothstep(0, 1, 1 - q)`. The region with the largest `s` wins.
5. **Displacement** (`amp = WarpAmplitude * mix(1, 0.3 + 1.4 r5, AmplitudeRandomizer) * s`, radial unit `u`, tangent `t` rotated by `(r4 - 0.5) * 2pi * DirectionRandomizer`):
   - **Curl**: `d = rotatedTangent * amp * 1.1` (pure tangential twist around the region center).
   - **Bulge**: `d = radial * amp`.
   - **Spherize**: `qsel = clamp(dist / (radCells * cell), 0, 1)`, `d = radial * amp * ((2/pi) asin(qsel) / qsel - 1) * qsel`.
6. **Edge Mode**: Repeat = clamp (`wrap 0`), Reflect = mirror (`wrap 2`), Wrap = repeat (`wrap 1`), Transparent = out-of-bounds pixels become (0,0,0,0) without sampling.
7. **Lookup**: one nearest-neighbour lookup (`filter = 0`) at `(x + dx, y + dy)`, skipped when `|dx| + |dy| <= 0.0001` (neutral early-out).
8. **Analytic Light Group** (Bulge/Spherize; skipped when all levels are 0): dome pseudo-normal `N = normalize(u * (qsel / max(sqrt(1 - qsel^2), 0.06)) * 0.55, 1)`, light vector from Light Direction/Elevation, `dif = max(N·L, 0)`, lit = smoothstep(1 - 0.85 * LightWidth/100, that + 0.35, dif). Light Level adds Screen-blended Light Color * lit; Shade Level multiplies (1 - smoothstep(0, 0.6, dif)) toward Shade Color; Specular Level adds Specular Color * pow(dif, 16).
9. **Views**: Grid draws white grid lines (cell = max(cell/4, 8) px) from the warped coordinates on dark gray with no lookup; Grid over Source overlays 85% white lines on the warped image.
10. **Mix with Original** (0..100%): `out = mix(result, source, mix / 100)`; skipped in Grid view.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grid, Grid over Source | Effect controls | Output = final warp; Grid = diagnostic grid from warped coordinates (no lookup); Grid over Source = grid lines overlaid on the warped image. |
| warp_type | enum | "Curl" | Curl, Bulge, Spherize | Effect controls | Type of geometric distortion per warp region: Curl = tangential twist around the region center; Bulge = radial expansion from the center; Spherize = rounded lens mapping ((2/pi) asin(q)). |
| density | float | 6 | 1..24 (cells) | Effect controls | Number of warp-region cells across the longer frame dimension (rounded; 1..24). Cell size = max(width, height) / Density. |
| warp_amplitude | float | 45 | 0..200 (px) | Effect controls | Overall strength of the generated distortions in pixels at full region falloff. |
| warp_amplitude_randomizer | float | 35 | 0..100 (percent) | Effect controls | Varies each region's amplitude: multiplier mix(1, 0.3 + 1.4 * r, value/100). |
| warp_direction_randomizer | float | 50 | 0..100 (percent) | Effect controls | Varies each region's warp direction over +/-180 degrees * value/100. |
| radius | float | 22 | 1..100 (percent) | Effect controls | Overall size of each warp region in percent of half the short frame side (capped internally at 2.5 cells). |
| radius_randomizer | float | 35 | 0..100 (percent) | Effect controls | Varies each region's radius: multiplier mix(1, 0.35 + 1.3 * r, value/100). |
| flow_direction | enum | "Right" | Right, Left, Up, Down | Effect controls | Primary drift direction of the warp regions over time. |
| flow_direction_randomizer | float | 25 | 0..100 (percent) | Effect controls | Spreads each region's drift direction around Flow Direction by +/-180 degrees * value/100. |
| flow_speed | float | 1 | 0..10 (x) | Effect controls | Rate at which warp regions drift across the image over time (phase speed; 0 freezes the flow). |
| flow_speed_randomizer | float | 25 | 0..100 (percent) | Effect controls | Varies each region's flow speed: multiplier mix(1, 0.25 + 1.5 * r, value/100). |
| random_seed | int | 1 | 0..9999 | Effect controls | Deterministic seed for the region layout and all procedural variations. Animating it jumps the pattern. |
| light_level | float | 0 | 0..200 (percent) | Bulge / Spherize Light | Intensity of analytic simulated light on Bulge/Spherize regions (0 = lighting stage skipped). |
| light_direction | float | 45 | -180..180 (degrees) | Bulge / Spherize Light | Horizontal direction of the simulated light. |
| light_elevation | float | 45 | 0..90 (degrees) | Bulge / Spherize Light | Vertical angle of the light source above the surface. |
| light_width | float | 50 | 0..100 (percent) | Bulge / Spherize Light | Width of the illuminated area: higher values lower the diffuse threshold. |
| light_color | color | "#ffffff" | color | Bulge / Spherize Light | Color of the simulated light. |
| shade_level | float | 0 | 0..100 (percent) | Bulge / Spherize Light | Intensity of shading on surfaces facing away from the light. |
| shade_color | color | "#000000" | color | Bulge / Spherize Light | Multiplicative color applied to shaded regions. |
| specular_level | float | 0 | 0..100 (percent) | Bulge / Spherize Light | Intensity of simulated specular highlights on Bulge/Spherize regions. |
| specular_color | color | "#ffffff" | color | Bulge / Spherize Light | Color of the simulated specular highlights. |
| edge_mode | enum | "Repeat" | Repeat, Transparent, Reflect, Wrap | Advanced | Sampling outside the source: Repeat = clamp/edge pixels, Transparent = alpha 0, Reflect = mirror, Wrap = repeat. |
| mix_with_original | float | 0 | 0..100 (percent) | Advanced | Blends the filtered result with the unfiltered source: 0 = fully warped, 100 = original. Adds one source read only when > 0. |

## Output and alpha notes

- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single pass, no extra inputs, no state.
- Premultiplied RGBA8 in/out. Warped lookups read premultiplied channels; alpha is warped with RGB unless Edge Mode Transparent returns 0 alpha outside the source.

## Caps, approximations and fuel

- **Omitted vendor controls**: Chromatic Separation controls (Chromatic Separation, Spread, Bias, Spectral Blend, Samples, Red/Green/Blue/Alpha Amount) are omitted because they require multiple per-channel lookups and would exceed the single-lookup HD fuel budget; GPU Rendering and shared host controls are not modelled.
- **Clean-room approximations**: the vendor's exact region distribution, animation motion, Curl/Bulge/Spherize displacement curves, lighting model and grid look are clean-room definitions. The region kernel matches the suite's `bcc_curl_dissolve` region generator for consistency; only the strongest region wins per pixel (single warp field, no dissolved-to layer).
- **Early-outs**: pixels outside every region (`best <= 1e-5`), zero displacement, Transparent out-of-bounds and Grid view cost **0 lookups**; lighting runs only when Light Level + Shade Level + Specular Level > 0.0001 and a region is active.
- **Fuel**: per pixel the shader performs 9 hash2 cell evaluations (pure arithmetic/hash, no sampling) and at most **1 nearest-neighbour RGBA lookup** (`filter = 0`, edge-mode wrap). `mix_with_original > 0` adds one source read via `sample_*` only when non-zero. No unbounded loops or multi-tap kernels; 1920x1080 stays within the NinoCut 1.8.0 budget (base 200M + 1024 fuel/pixel, cap 2B).

## Presets

- `gentle_swirl`: Default organic curl field (6 cells, 45 px amplitude, 22% radius).
- `energetic`: Dense 10-cell field with stronger 70 px swirls and faster flow.
- `bulge_cells`: Bulging warp regions with warm analytic light, shade and specular.
- `spherize_cells`: Spherical lens regions with soft lighting.
- `fast_flow`: Fast leftward drift with 8 cells and 50 px amplitude.
- `grid_preview`: Diagnostic grid overlaid on the warped image.
