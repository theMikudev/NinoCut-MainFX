# BCC+ Bulge

Clean-room NinoCut remake of the documented **BCC+ Bulge** effect (Boris FX Continuum 2027, category BCC Warp). The vendor page describes a warp that expands or contracts pixels around a Center Point, with Distortion Type (Bulge/Spherize), Amount, Falloff, Depth, Radius, Taper, Stretch, Stretch Angle, a Light Group, Chromatic Separation, Pinning (Edge Pin + two Point Pins), Edge Mode, View (Output/Grid/Grid over Source) and Mix with Original. Defaults, ranges and formulas are clean-room choices of this plugin (the research notes list controls only).

## Behavior

For each output pixel `(x, y)`:

1. **Local coordinates and stretch**: `dx = x - center.x * width`, `dy = y - center.y * height`. Rotate by Stretch Angle and divide the stretch-axis component by `s = 1 + Stretch/100` (or `1/(1 - Stretch/100)` for negative Stretch), giving rotated-frame coordinates `(u, v)`, radius `r = hypot(u, v)` and `q = r / Radius`.
2. **Radius early-out**: if `q >= 1`, the pixel keeps its source position (zero lookups).
3. **Taper and Falloff**: `w = 1 - smoothstep(1 - Taper/100, 1, q)` (Taper = 0 keeps `w = 1`), then `w *= 1 - Falloff/100 * q^2`.
4. **Bulge**: `k = 1.2 * Amount/100`; radius ratio `rho = pow(q, exp(k * Depth/100 * w)) + Falloff/100 * 0.25 * k * q * (1 - q)`. Positive Amount samples closer to the center (content expands outward), negative Amount pinches.
5. **Spherize**: `rho = q + ((2/pi) * asin(q) - q) * clamp((Amount/100) * (Depth/100) * w, -2, 2)`.
6. **Sample position**: scale `(u, v)` by `rho / q` and rotate/scale back: `sx = cx + s * (u * f * cos a - v * f * sin a)`, `sy = cy + s * (u * f * sin a + v * f * cos a)`.
7. **Pinning**: Edge Pin fades displacement to zero over Edge Pin Width from the selected edge(s); each Point Pin multiplies displacement by `1 - Strength/100 * (1 - dist/radius)^mix(1, 6, Hardness/100)`. The combined attenuation is applied to `(sx - x, sy - y)`.
8. **Edge Mode**: Repeat = clamp (`wrap 0`), Reflect = mirror (`wrap 2`), Wrap = repeat (`wrap 1`), Transparent = out-of-bounds pixels return (0,0,0,0) without sampling.
9. **Lookup**: one nearest-neighbour lookup (`filter = 0`) at `(sx, sy)`, skipped when the attenuated displacement is below 0.0001 px (neutral early-out).
10. **Light Group** (analytic, no extra lookups): a dome pseudo-normal is built from the stretched-frame radial direction and `q`, the light direction from Light Angle/Elevation, diffuse = `max(N·L, 0)` shaped by `smoothstep(1 - 0.85*LightWidth/100, that + 0.08 + 0.6*LightFocus/100, diffuse)`; Ambient Light multiplies the image first, then the tinted light is Screen- or Add-blended.
11. **Views**: Grid draws white grid lines (cell = max(Radius/8, 16) px) from warped coordinates on dark gray with no lookup; Grid over Source overlays them at 85% on the warped image.
12. **Mix with Original** (0..100%): `out = mix(result, source, mix/100)`; 0 = fully distorted, 100 = source. Skipped in Grid view.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grid, Grid over Source | Effect controls | Output = final distortion; Grid = diagnostic white warp grid on dark background (no source lookup); Grid over Source = grid lines overlaid on the warped source. |
| distortion_type | enum | "Bulge" | Bulge, Spherize | Effect controls | Bulge = radial power distortion around Center Point; Spherize = maps the affected region onto a spherical surface using the (2/pi) asin(q) projection. |
| center | vec2 | [0.5,0.5] | normalized / noise units | Effect controls | Distortion center in normalized layer coordinates; pixel center = (center.x * width, center.y * height). |
| amount | float | 60 | -100..100 (percent) | Effect controls | Strength and apparent height: positive values bulge outward toward the viewer, negative values pinch inward. |
| radius | float | 220 | 1..4096 (px) | Effect controls | Pixel radius of the affected region around Center Point; pixels with normalized q >= 1 are returned unchanged with zero lookups. |
| falloff | float | 25 | 0..100 (percent) | Effect controls | Perspective-like falloff: reduces the distortion weight toward the rim (1 - falloff/100 * q^2) and adds a curvature term falloff * 0.25 * k * q * (1 - q) in Bulge mode. |
| depth | float | 100 | 0..200 (percent) | Effect controls | Apparent depth of the distorted surface; scales the distortion exponent / Spherize mix (0 = flat/identity, 100 = normal, 200 = double). |
| taper | float | 35 | 0..100 (percent) | Effect controls | Gradually reduces distortion near the outer boundary: w = 1 - smoothstep(1 - taper/100, 1, q). 0 keeps full strength up to Radius with a crisp boundary; 100 fades from the center to 0 at Radius. |
| stretch | float | 0 | -90..400 (percent) | Effect controls | Changes the aspect ratio of the distortion region along the Stretch Angle axis: positive values elongate (axis scale 1 + value/100), negative values squeeze (1 / (1 - value/100)). |
| stretch_angle | float | 0 | -180..180 (degrees) | Effect controls | Orientation of the stretch axis relative to horizontal. |
| light_level | float | 0 | 0..200 (percent) | Light Group | Intensity of analytic simulated lighting on the distorted dome. 0 = lighting stage skipped (no extra cost). |
| light_color | color | "#ffffff" | color | Light Group | Tint of the simulated light added/screened onto the distorted surface. |
| light_angle | float | 45 | -180..180 (degrees) | Light Group | Horizontal direction of the simulated light source (0 = from +X, 90 = from +Y/down). |
| light_elevation | float | 45 | 0..90 (degrees) | Light Group | Vertical angle of the light source above the surface. |
| light_width | float | 50 | 0..100 (percent) | Light Group | Width of the illuminated region: higher values lower the diffuse threshold so more of the bulge is lit. |
| light_focus | float | 50 | 0..100 (percent) | Light Group | Softness of the light transition: higher values make the lit band wider and more diffuse, lower values keep it narrower and sharper. |
| ambient_light | float | 100 | 0..200 (percent) | Light Group | Uniform illumination multiplier applied to the sampled image before lighting (100 = unchanged). |
| light_blend | enum | "Screen" | Screen, Add | Light Group | How analytic lighting is combined with the image: Screen (highlight-preserving) or Add (luminance-weighted additive). |
| edge_pin | enum | "None" | None, All, Left, Right, Top, Bottom | Pinning Group | Constrains the effect along selected frame edges using smoothstep attenuation over Edge Pin Width. |
| edge_pin_width | float | 32 | 0..2048 (px) | Pinning Group | Distance from pinned frame edges over which the distortion is faded to zero. |
| pin1_position | vec2 | [0.25,0.25] | normalized / noise units | Point Pin 1 | Normalized position of the first pin point. |
| pin1_strength | float | 0 | 0..100 (percent) | Point Pin 1 | How strongly the first pin point suppresses distortion inside its radius (0 = off, 100 = fully pinned at center). |
| pin1_radius | float | 120 | 0..4096 (px) | Point Pin 1 | Radius of influence around the first pin point. |
| pin1_hardness | float | 50 | 0..100 (percent) | Point Pin 1 | Sharpness of the pin falloff: exponent mix(1, 6, hardness) applied to (1 - dist/radius). |
| pin2_position | vec2 | [0.75,0.75] | normalized / noise units | Point Pin 2 | Normalized position of the second pin point. |
| pin2_strength | float | 0 | 0..100 (percent) | Point Pin 2 | How strongly the second pin point suppresses distortion inside its radius. |
| pin2_radius | float | 120 | 0..4096 (px) | Point Pin 2 | Radius of influence around the second pin point. |
| pin2_hardness | float | 50 | 0..100 (percent) | Point Pin 2 | Sharpness of the second pin falloff. |
| edge_mode | enum | "Repeat" | Repeat, Transparent, Reflect, Wrap | Effect controls | Sampling outside the source: Repeat extends edge pixels (clamp), Transparent returns transparent black, Reflect mirrors, Wrap repeats periodically. |
| mix_with_original | float | 0 | 0..100 (percent) | Effect controls | Blends the result with the unfiltered source: 0 = fully distorted, 100 = original source. Adds one source read only when > 0. |

## Output and alpha notes

- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single pass, no extra inputs, no state.
- Premultiplied RGBA8 in/out; warped samples read premultiplied RGBA directly. Alpha follows the warped lookup (or 0 for Transparent out-of-bounds); Mix blends all four channels.

## Caps, approximations and fuel

- **Omitted vendor controls**: Chromatic Separation Group (Spread, Bias, Spectral Blend, Samples, Red/Green/Blue/Alpha Amount) is omitted because per-channel offsets would need 3+ source lookups per pixel and risk the 1.8.0 HD fuel budget; GPU Rendering and shared Mocha/Pixel Chooser/Compare controls are host-side and not modelled.
- **Clean-room approximations**: the vendor's exact Bulge/Spherize displacement curves, Taper/Falloff/Depth interaction, pin falloff, analytic lighting normal (surface shading is derived from the geometry, not from image luminance) and grid appearance are clean-room interpretations of the documented control descriptions; default ranges/values are clean-room choices.
- **Early-outs**: `q >= 1` (outside Radius) costs 0 lookups; Transparent out-of-bounds costs 0 lookups; Grid view costs 0 lookups; unchanged pixels (`|sx-x|+|sy-y| <= 0.0001`) use the default source channels with no explicit lookup. Lighting runs only when Light Level > 0.0001; Point Pins only when Strength > 0 and Radius > 0.
- **Fuel**: at defaults every pixel inside Radius performs **1 nearest RGBA lookup** (`filter = 0`, edge-mode wrap) plus closed-form trig/pow/asin math; pixels outside perform none. `mix_with_original > 0` adds one nominal source read via `sample_*` only when non-zero. No loops or multi-tap kernels, so 1920x1080 stays inside the NinoCut 1.8.0 budget (base 200M + 1024 fuel/pixel, cap 2B).

## Presets

- `classic_bulge`: Default outward bulge with soft taper at 60% amount over 220 px.
- `spherize`: Full spherical projection at 100% amount over a 240 px radius.
- `pinch`: Negative amount pulls pixels inward with increased depth.
- `wide_bulge`: Elongated 60% stretch axis bulge at 20 degrees over 320 px.
- `lit_bulge`: Bulge with warm analytic lighting from the lower-left.
- `pinned_edges`: Strong bulge pinned across all frame edges over 64 px.
- `grid_preview`: Diagnostic distortion grid overlaid on the warped source.
