# BCC Turbulence

Clean-room NinoCut remake of the documented **BCC Turbulence** effect (Boris FX Continuum 2027, category BCC Warp). The vendor page describes it as essentially a Displacement Map filter connected to a Noise Map 2 filter: it creates auto-animated gel-like distortion fields from a built-in noise map and turbulence controls. The documented controls cover View Texture, Scale, Intensity, Reference Level, Distortion Group (Process Alpha Only, Master, X/Y Displacement, X/Y Reference Levels), Texture Geometrics (Aspect, Offset X/Y, Anchor, Rotation, Noise Type, Seed, Interpolation), Turbulence Settings (Turbulence, Feedback, Sub Scaling, Turbulence Aspect/Rotation/X/Y/Mix), Modulation, Flow Rate/Direction and Morph Start/Rate. Defaults, ranges, formulas and the noise basis are clean-room choices of this plugin.

## Behavior

For each output pixel `(x, y)`:

1. **Base coordinates**: relative to Anchor `(anchor.x * width, anchor.y * height)`; local y is divided by `Aspect/100` (applied before rotation); rotate by `-Rotation`; divide by cell size `160 px * Scale/100`; add `2 * Offset` and the flow drift `Flow Rate * time * (cos Flow Direction, sin Flow Direction)`.
2. **Layered noise**: `layers = clamp(round(Turbulence), 1, 6)`. Layer `k` starts from the base coordinates, subtracts accumulated per-layer offsets `k * Turbulence X/Y`, divides y by accumulated `Turbulence Aspect/100`, rotates by accumulated `k * Turbulence Rotation`, and divides by accumulated scale `Sub Scaling/100` per layer. Two decorrelated 3D noise samples are evaluated per layer at `(u + 3.1, v + 7.7, z)` (seed `seed + 13.7 k`) and `(u + 19.3, v + 2.9, z)` (seed `seed + 53.7 + 13.7 k`), where `z = Morph Start + Morph Rate * time + Feedback * feedbackAccum * 1.5 + 0.37 k`.
3. **Noise Type** (per sample): Smooth = `noise3`; Fractal = `fbm3(..., 2 octaves)`; Turbulent = `|2 * fbm3(..., 2) - 1|`; Ridged = `1 - |2 * noise3 - 1|`; Cells = `worley2(u + 0.37 z, v - 0.23 z, seed)`.
4. **Turbulence Mix / Feedback**: layer 0 has weight 1; each following layer has weight `Turbulence Mix/100`. Output is the weighted average. Feedback accumulator blends each layer's noise `mix(acc, layerValue, 0.5)` and feeds the next layer's Z when Feedback > 0.
5. **Noise output**: `n = clamp(0.5 + (n - 0.5) * Intensity/100 + (Reference Level - 50)/100, 0, 1)` for both fields.
6. **Displacement**: `dx = (X Reference/100 - nx) * X Displacement * 2 * Master/100`, `dy = (Y Reference/100 - ny) * Y Displacement * 2 * Master/100`. Reference 0 pushes all pixels toward negative X (left/up), 100 toward positive X (right/down), 50 is centered.
7. **Edge Mode**: Repeat = clamp (`wrap 0`), Reflect = mirror (`wrap 2`), Wrap = repeat (`wrap 1`), Transparent = out-of-bounds pixels return (0,0,0,0) without sampling.
8. **Lookup**: one nearest-neighbour lookup (`filter = 0`) at `(x + dx, y + dy)`. Neutral pixels (`|dx| + |dy| <= 0.0001`) keep the default source pixel with no explicit lookup. `View Texture` outputs the nx noise field as opaque grayscale with no lookup.
9. **Process Alpha Only**: warped alpha is sampled at `(x + dx, y + dy)`; original straight RGB (premultiplied RGB / original alpha) is kept and re-premultiplied by the new alpha. No visible change on opaque footage.
10. **Mix with Original** (0..100%): `out = mix(result, source, mix / 100)`; 100 = original source.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view_texture | bool | false | bool | Effect controls | When true, displays the internal noise map as an opaque grayscale image (X displacement noise field) instead of warping the source; zero source lookups. |
| scale | float | 100 | 1..800 (percent) | Effect controls | Scales all layers of the noise output: base noise cell size = 160 px * Scale / 100, so larger values give fewer, larger features. |
| intensity | float | 100 | 0..400 (percent) | Effect controls | Noise contrast around 0.5: n' = clamp(0.5 + (n - 0.5) * Intensity/100 + (Reference Level - 50)/100, 0, 1). |
| reference_level | float | 50 | 0..100 (percent) | Effect controls | Phase/offset applied to the noise output (50 = neutral; shifts the mid-level of the noise map). |
| process_alpha_only | bool | false | bool | Distortion Group | Distorts only the alpha channel, keeping the underlying straight RGB color unchanged (re-premultiplied by the warped alpha). No visible change on opaque footage. |
| master | float | 100 | 0..400 (percent) | Distortion Group | Scales both X and Y displacements together (0 = neutral, 100 = full X/Y Displacement values). |
| x_displacement | float | 30 | 0..500 (px) | Distortion Group | Maximum horizontal displacement in pixels at full noise swing: dx = (X Reference - nx) * 2 * X Displacement * Master/100. |
| y_displacement | float | 30 | 0..500 (px) | Distortion Group | Maximum vertical displacement in pixels: dy = (Y Reference - ny) * 2 * Y Displacement * Master/100. |
| x_reference | float | 50 | 0..100 (percent) | Distortion Group | Noise value treated as zero horizontal displacement: 0 pushes all pixels left, 100 pushes all right, 50 is centered. |
| y_reference | float | 50 | 0..100 (percent) | Distortion Group | Noise value treated as zero vertical displacement: 0 pushes up, 100 pushes down, 50 is centered. |
| aspect | float | 100 | 10..400 (percent) | Texture Geometrics Group | Stretches the effect vertically before rotation: local y is divided by Aspect/100 relative to Anchor. |
| offset | vec2 | [0,0] | normalized / noise units | Texture Geometrics Group | Offsets the noise field in noise-space units (multiplied by 2 internally; units are not pixels). Range -10..10. |
| anchor | vec2 | [0.5,0.5] | normalized / noise units | Texture Geometrics Group | Normalized anchor point (anchor.x * width, anchor.y * height) around which the effect is scaled and rotated. |
| rotation | float | 0 | -360..360 (degrees) | Texture Geometrics Group | Rotates the effect around Anchor, applied after Aspect and Offset. |
| noise_type | enum | "Smooth" | Smooth, Fractal, Turbulent, Ridged, Cells | Texture Geometrics Group | Clean-room noise basis per layer: Smooth = 3D value noise; Fractal = 2-octave fbm3; Turbulent = /2*fbm3 - 1/; Ridged = 1 - /2*noise3 - 1/; Cells = worley2 F1 distance. |
| seed | int | 1 | 0..9999 | Texture Geometrics Group | Deterministic seed for the 3D noise space; changing it changes the pattern, animating it jumps. |
| turbulence | int | 3 | 1..6 | Turbulence Settings Group | Number of noise layers. Increasing it makes the field more complex and slower; capped at 6 layers for the 1.8.0 HD fuel budget. |
| feedback | float | 0 | 0..100 (percent) | Turbulence Settings Group | Feeds each layer's noise output back into the Z coordinate of the next layer (x1.5 noise units), producing a gnarlier recursive look. |
| sub_scaling | float | 55 | 10..200 (percent) | Turbulence Settings Group | Scale of each layer relative to the previous one: > 100 makes each layer larger, < 100 smaller (coordinate scale multiplied per layer). |
| turbulence_aspect | float | 100 | 10..400 (percent) | Turbulence Settings Group | Vertical aspect of each layer relative to the previous one applied before the layer rotation: > 100 stretches each layer in Y, < 100 squeezes it. |
| turbulence_rotation | float | 0 | -180..180 (degrees) | Turbulence Settings Group | Rotates each layer relative to the previous one. |
| turbulence_offset | vec2 | [0,0] | normalized / noise units | Turbulence Settings Group | Offsets each layer relative to the previous one in noise-space units (accumulated per layer). |
| turbulence_mix | float | 50 | 0..100 (percent) | Turbulence Settings Group | Weight of each successive layer relative to the previous accumulated noise: low values make turbulence layers barely visible, high values give them equal weight. |
| flow_rate | float | 0 | -10..10 (x/s) | Animation Group | Causes the noise to flow through the image: offsets the noise coordinates over time at this rate along Flow Direction. |
| flow_direction | float | 0 | -360..360 (degrees) | Animation Group | Direction of the Flow Rate drift (0 = +X, 90 = +Y). |
| morph_start | float | 0 | -100..100 (z) | Animation Group | Initial Z coordinate in the 3D noise space. |
| morph_rate | float | 0 | -10..10 (z/s) | Animation Group | Auto-animates Morph Start over time (Z = Morph Start + Morph Rate * time). |
| edge_mode | enum | "Repeat" | Repeat, Transparent, Reflect, Wrap | Advanced | Clean-room extension for out-of-frame displacement samples: Repeat = clamp, Transparent = alpha 0, Reflect = mirror, Wrap = repeat. |
| mix_with_original | float | 0 | 0..100 (percent) | Advanced | Blends the displaced result with the unfiltered source: 0 = fully displaced, 100 = original source. Adds one source read only when > 0. |

## Output and alpha notes

- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single pass, no extra inputs, no state.
- Premultiplied RGBA8 in/out. Normal mode warps all four premultiplied channels with one lookup. View Texture writes alpha 1. Process Alpha Only preserves straight RGB and re-premultiplies by warped alpha.

## Caps, approximations and fuel

- **Omitted vendor controls**: Modulation Group (Modulation 1 Shape / Invert Modulation / View Modulation / Modulation Dest / Amount / Reference, layer picker, Off/Layer/Layered Noise/Ripple/Wave/Radial Wipe/Ring/Linear Gradient/Distance to Line shapes, Zoom-Rotation Center, Disp. Angle) is omitted; the Interpolation menu (Spline/Linear/etc.) is not exposed — Smooth uses NinoCut's smooth 3D value noise; GPU Rendering and shared Mocha/Pixel Chooser/Compare controls are not modelled. `edge_mode` and `mix_with_original` (Advanced) are clean-room extensions following the suite's other displacement warps.
- **Clean-room approximations**: the internal Noise Map 2 basis, layer blending/feedback formulas, Noise Type mapping, reference-level phase interpretation and Displacement conversion are clean-room definitions derived only from the documented control descriptions. The vendor's exact noise library is not published.
- **Fuel caps**: Turbulence is capped at **6 layers** and Noise Type Fractal/Turbulent use **2 fbm octaves** per layer; each layer evaluates 2 3D noise fields (Smooth/Ridged = 2 noise3, Fractal/Turbulent = 2 x 2 fbm3 octaves, Cells = 2 worley2). Default Turbulence 3 Smooth = 6 noise3 calls per pixel plus **1 nearest-neighbour RGBA lookup** (`filter = 0`). At higher Turbulence/octave settings the analytic cost grows and can approach the NinoCut 1.8.0 HD budget (base 200M + 1024 fuel/pixel, cap 2B); reduce Turbulence if fuel is exhausted.
- **Early-outs**: View Texture, Transparent out-of-bounds and zero-displacement pixels cost 0 lookups; Process Alpha Only uses 4 nominal source reads (`sample_*` straight RGB + 1 alpha lookup) only when selected; `mix_with_original > 0` adds one nominal source read via `sample_*` only when non-zero.

## Presets

- `gel_warp`: Default gel-like turbulence: 3 layers, 30 px X/Y displacement, smooth noise.
- `liquid_flow`: 4 turbulent layers flowing at 0.6 units/s with slow morphing.
- `morph_cloud`: Fractal noise morphing over time at larger 130% scale.
- `ridged_glass`: Ridged noise with 40% feedback and stronger layer mix.
- `cells_drift`: Worley cell noise drifting slowly with 35 px displacement.
- `texture_preview`: Shows the internal turbulence noise map (no source lookup).
