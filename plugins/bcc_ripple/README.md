# BCC+ Ripple

Clean-room NinoCut remake of the documented **BCC+ Ripple** effect (Boris FX Continuum 2027, category BCC Warp). The vendor page describes a filter that simulates water ripples spreading outward from an origin point, with up to three independent ripples auto-animated using a variety of wave shapes. Documented controls cover three Ripple groups (Center Point, Radius, Height, Perpendicular Height, Wave Width, Speed, Phase, Inside Radius, Falloff; Enable and Link Center Point for ripples 2/3), a Global Group, Waveform Group, Light Group, Film Glow Group, Lens Distortion Group, Edge Mode, Mix with Original and GPU Rendering. Defaults, ranges and formulas are clean-room choices of this plugin.

## Behavior

For each output pixel `(x, y)`:

1. **Elliptical local coordinates** (shared Stretch/Stretch Angle): rotate `(x - cx, y - cy)` by Stretch Angle and divide the stretch-axis component by `s = 1 + Stretch/100` (or `1/(1 - Stretch/100)` for negative Stretch), giving `(u, v)`, distance `r = hypot(u, v)` and `q = r / Radius`.
2. **Active ripple check**: a ripple contributes only if enabled (2, 3), `Height` or `Perpendicular Height` is non-zero and `q < 1`.
3. **Envelope**: `in = Inside Radius/100`, `f = Falloff/100`, `band = max((1 - in) * f * 0.5, 0.0001)`; `env = smoothstep(in, in + band, q) * (1 - smoothstep(1 - band, 1, q))`.
4. **Phase and waveform**: `phi = 2pi * (r / Wave Width - Speed * time) + radians(Phase)`; `w = shape(phi)` with clean-room shapes Sine (`sin phi`), Triangle (`4|fract(phi/2pi) - 0.5| - 1`), Rounded (`(2/pi) atan(2.5 sin phi)`), Square (`tanh(6 sin phi)`), Spectrum (3-harmonic sum normalised by 1/1.8333). Wave Distortion reshapes `w' = w + WaveDistortion/100 * 0.5 * (1 - |w|)`.
5. **Displacement**: intensity scale is 0.1 (Low), 1 (Normal) or 10 (Super). Radial unit vector is the normalised gradient of `r` in image space (handles stretch); tangent is the 90-degree rotation of that unit vector. Radial term = `Height * scale * env * w'`; tangential term = `PerpHeight * scale * env * cos(phi)` scaled by `q^0` (Off), `q` (On), `q^2` (Super Twirl) or `q^3` (Hyper Twirl). Total sample position = `(x, y) + sum(radial * ur + tangential * tangent)` over ripples 1..3.
6. **Edge Mode**: Repeat = clamp (`wrap 0`), Reflect = mirror (`wrap 2`), Wrap = repeat (`wrap 1`), Transparent = out-of-bounds pixels return (0,0,0,0) without sampling.
7. **Lookup**: one nearest-neighbour lookup (`filter = 0`) at the summed sample position. If total displacement length <= 0.000001 px the default source channels are kept (neutral early-out, zero lookups).
8. **Analytic Light Group** (no extra lookups): per ripple the wave slope along the light direction is accumulated: `lit += env * (Height * scale / WaveWidth) * dShape(phi) * dot(ur, lightDir)`. After sampling, when Light Level > 0: `gain = clamp(Ambient/100 + LightLevel/100 * clamp(lit, -2, 2), 0, 4)`, tint = `mix(white, Light Color, clamp(LightLevel/100, 0, 1))`; RGB = `clamp(RGB * gain * tint, 0, 1)`. With Light Level = 0 only the Ambient Light multiplier is applied (when not 100).
9. **Mix with Original** (0..100%): `out = mix(result, source, mix / 100)`; 100 = original source.

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| center1 | vec2 | [0.5,0.5] | normalized / noise units | Ripple 1 Group | Position of the first ripple origin in normalized layer coordinates; pixel center = (center.x * width, center.y * height). |
| radius1 | float | 220 | 1..4096 (px) | Ripple 1 Group | Pixel radius of the first ripple; pixels with elliptical distance q >= 1 are unaffected by this ripple. |
| height1 | float | 18 | -200..200 (px) | Ripple 1 Group | Radial wave strength in pixels: sample displacement = Height * IntensityScale * envelope * wave(phase) along the radial direction. |
| perp_height1 | float | 0 | -200..200 (px) | Ripple 1 Group | Tangential displacement perpendicular to wave motion: Perpendicular Height * IntensityScale * envelope * cos(phase) * TwirlWeight. |
| wave_width1 | float | 40 | 1..1000 (px) | Ripple 1 Group | Distance between wave peaks in pixels: phase = 2pi * (r / Wave Width - Speed * time) + radians(Phase). |
| speed1 | float | 0.5 | -20..20 (cycles/s) | Ripple 1 Group | Wave motion over time in cycles per second; positive values move peaks outward, negative inward. |
| phase1 | float | 0 | -360..360 (degrees) | Ripple 1 Group | Offsets the wave peak position (added in radians). |
| inside_radius1 | float | 0 | 0..95 (percent) | Ripple 1 Group | Size of the ripple interior as fraction of Radius before the wave fades in (0 = wave starts at the center). |
| falloff1 | float | 35 | 1..100 (percent) | Ripple 1 Group | Softness of the radius interior and exterior: envelope band width = (1 - Inside Radius) * Falloff/100 * 0.5; 100 gives a full bell across the radius. |
| enable2 | bool | false | bool | Ripple 2 Group | Toggles the second ripple on or off. |
| link_center2 | bool | true | bool | Ripple 2 Group | When true, the second ripple uses Center Point 1; when false it uses Center Point 2. |
| center2 | vec2 | [0.35,0.4] | normalized / noise units | Ripple 2 Group | Position of the second ripple origin (used when Link Center Point is off). |
| radius2 | float | 170 | 1..4096 (px) | Ripple 2 Group | Pixel radius of the second ripple. |
| height2 | float | -12 | -200..200 (px) | Ripple 2 Group | Radial wave strength of the second ripple in pixels. |
| perp_height2 | float | 0 | -200..200 (px) | Ripple 2 Group | Tangential displacement strength of the second ripple. |
| wave_width2 | float | 32 | 1..1000 (px) | Ripple 2 Group | Distance between wave peaks of the second ripple. |
| speed2 | float | 0.5 | -20..20 (cycles/s) | Ripple 2 Group | Time rate of the second ripple in cycles per second. |
| phase2 | float | 90 | -360..360 (degrees) | Ripple 2 Group | Phase offset of the second ripple. |
| inside_radius2 | float | 10 | 0..95 (percent) | Ripple 2 Group | Interior fraction of the second ripple. |
| falloff2 | float | 40 | 1..100 (percent) | Ripple 2 Group | Envelope softness of the second ripple. |
| enable3 | bool | false | bool | Ripple 3 Group | Toggles the third ripple on or off. |
| link_center3 | bool | true | bool | Ripple 3 Group | When true, the third ripple uses Center Point 1; when false it uses Center Point 3. |
| center3 | vec2 | [0.68,0.6] | normalized / noise units | Ripple 3 Group | Position of the third ripple origin (used when Link Center Point is off). |
| radius3 | float | 150 | 1..4096 (px) | Ripple 3 Group | Pixel radius of the third ripple. |
| height3 | float | 10 | -200..200 (px) | Ripple 3 Group | Radial wave strength of the third ripple in pixels. |
| perp_height3 | float | 0 | -200..200 (px) | Ripple 3 Group | Tangential displacement strength of the third ripple. |
| wave_width3 | float | 26 | 1..1000 (px) | Ripple 3 Group | Distance between wave peaks of the third ripple. |
| speed3 | float | 0.5 | -20..20 (cycles/s) | Ripple 3 Group | Time rate of the third ripple in cycles per second. |
| phase3 | float | 180 | -360..360 (degrees) | Ripple 3 Group | Phase offset of the third ripple. |
| inside_radius3 | float | 10 | 0..95 (percent) | Ripple 3 Group | Interior fraction of the third ripple. |
| falloff3 | float | 40 | 1..100 (percent) | Ripple 3 Group | Envelope softness of the third ripple. |
| wave_shape | enum | "Sine" | Sine, Triangle, Rounded, Square, Spectrum | Waveform Group | Clean-room Shape/Spectrum waveform menu: Sine = sin(phi); Triangle = 4/fract(phi/2pi) - 0.5/ - 1; Rounded = (2/pi) atan(2.5 sin phi); Square = tanh(6 sin phi); Spectrum = (sin phi + 0.5 sin(2phi + 0.7) + 0.333 sin(3phi + 1.9)) / 1.833. |
| wave_distortion | float | 0 | -100..100 (percent) | Waveform Group | Reshapes the wave: w' = w + value/100 * 0.5 * (1 - /w/), changing displacement at non-peak (zero-crossing) points while leaving peaks unchanged; negative values invert the emphasis. |
| twirl_perp | enum | "Off" | Off, On, Super Twirl, Hyper Twirl | Waveform Group | Angular behavior of Perpendicular Height: perpendicular displacement is scaled by q^0 (Off), q^1 (On), q^2 (Super Twirl) or q^3 (Hyper Twirl), growing with distance from the ripple center. |
| intensity | enum | "Normal" | Normal, Low, Super | Waveform Group | Scales both Height and Perpendicular Height: Normal = x1, Low = x0.1 (fine control for small ripples), Super = x10 (exaggerated waves). |
| stretch | float | 0 | -90..400 (percent) | Waveform Group | Stretches or squeezes the ripple along Stretch Angle: the stretch-axis coordinate is divided by 1 + value/100 (or 1/(1 - value/100) for negative values), producing elliptical ripples. |
| stretch_angle | float | 0 | -180..180 (degrees) | Waveform Group | Orientation of the ripple stretch axis relative to horizontal. |
| light_level | float | 0 | 0..200 (percent) | Light Group | Intensity of analytic simulated lighting derived from the wave slope along Light Angle (0 = lighting stage skipped, no extra math). |
| light_color | color | "#ffffff" | color | Light Group | Color tint of the analytic light; mixes from white toward this color as Light Level rises. |
| light_angle | float | 45 | -180..180 (degrees) | Light Group | Direction from which the ripple slope is lit (projection of the radial gradient on the light vector). |
| ambient_light | float | 100 | 0..200 (percent) | Light Group | Uniform illumination multiplier applied to the warped image: 100 = unchanged, lower darkens, higher brightens. |
| edge_mode | enum | "Repeat" | Repeat, Transparent, Reflect, Wrap | Advanced | Clean-room edge handling for displaced samples beyond the frame: Repeat = clamp, Transparent = alpha 0, Reflect = mirror, Wrap = repeat. |
| mix_with_original | float | 0 | 0..100 (percent) | Advanced | Clean-room extension for parity with the suite: blends the rippled result with the unfiltered source, 0 = fully rippled, 100 = original source. Adds one source read only when > 0. |

## Output and alpha notes

- Output: `"formats": ["rgba8"], "dimensions": "same"`. Single pass, no extra inputs, no state.
- Premultiplied RGBA8 in/out; the summed displacement coordinates sample premultiplied RGBA directly. Transparent out-of-bounds returns premultiplied (0,0,0,0). Ambient/light modulation multiplies RGB only and leaves alpha untouched.

## Caps, approximations and fuel

- **Omitted vendor controls**: Film Glow Group (glow Intensity/Color/Radius/Radius X/Y/Desaturation/Threshold/Red/Green/Blue Scale, secondary glow), Lens Distortion Group (Distortion, Anamorphic Squeeze, Curvature X/Y, Center, Edge Mode), Global Group scale fields, Light Width/Light Focus/Light Elevation/Blend Mode, Spectrum Hybrid / Spectrum Blend Strength (replaced by the Spectrum waveform option), Allow Resizing, GPU Rendering and shared host controls are omitted. Light is an analytic wave-slope modulation rather than a multi-tap height-field lighting pass, and `edge_mode` / `mix_with_original` are clean-room extensions for suite parity.
- **Clean-room approximations**: exact radius/envelope, waveform formulas, Wave Distortion shaping, light slope model, default ranges and preset values are clean-room interpretations of the documented control descriptions; the vendor does not publish formulas or defaults.
- **Early-outs**: ripples with zero Height and Perpendicular Height, disabled ripples 2/3, pixels with `q >= 1` for every ripple and neutral pixels (`|d| <= 1e-6`) perform **0 lookups**. Light slope evaluation (`rp_dshape`, 2 extra shape evaluations per active ripple) runs only when Light Level > 0.0001.
- **Fuel**: all active ripples are summed analytically before sampling, then **1 nearest-neighbour RGBA lookup** (`filter = 0`, edge-mode wrap) per displaced pixel; no extra taps for additional ripples. `mix_with_original > 0` adds one nominal source read via `sample_*` only when non-zero. No loops; 1920x1080 stays inside the NinoCut 1.8.0 budget (base 200M + 1024 fuel/pixel, cap 2B).

## Presets

- `pond`: Single gentle drop at center: 220 px radius, 18 px height, 40 px waves.
- `wide_swell`: Broad slow swells: 420 px radius, 30 px height, 110 px wave width.
- `triple_drop`: Three independent drops at different positions, radii and phases.
- `cross_ripple`: Radial and 90-degree tangential waves together, twirling away from the center.
- `stretched_low`: Low intensity fine ripple stretched 80% at 30 degrees.
- `lit_water`: Stronger waves with cool directional analytic lighting.
- `square_wave`: Square waveform with 25% distortion over a 300 px radius.
- `spectrum_ring`: Spectrum waveform with a second faster ripple linked to the same center.
