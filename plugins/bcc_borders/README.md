# BCC+ Borders

Clean-room NinoCut remake of the documented **BCC+ Borders** effect (Boris FX Continuum 2027, category BCC Art Looks). The official documentation describes "a range of pre-made borders" (11 choices plus **Custom** for variable colour and softening) and the controls Type, Orientation, Invert, Size, Color, Roughness, Softness, Randomize, Scale, Rotate, Mix with Original and GPU Rendering. The vendor's exact style names/patterns, internal math, ranges and defaults are not documented; all numeric values and style definitions below are clean-room choices of this plugin.

## Behavior

The border is synthesized analytically per pixel in a single pass (no auxiliary passes; the source is only sampled when border coverage at that pixel is non-zero).

1. **Local frame.** Centred pixel coordinates `cx = x - (width/2 - 0.5)`, `cy = y - (height/2 - 0.5)`. Total clockwise rotation `theta = Orientation (0/90/180/270 deg) + Rotate (deg)`; local coordinates are `lx = cx*cos(theta) + cy*sin(theta)`, `ly = -cx*sin(theta) + cy*cos(theta)`. Positive Rotate turns the border clockwise. Edge distances: `ex = width/2 - |lx|`, `ey = height/2 - |ly|`, `edge = min(ex, ey)` (pixels from the nearest frame edge in the local frame).
2. **Border shape.** Each Type produces a signed distance `sd` in pixels: **positive inside the border**, negative in the clear picture area. Rectangular/rounded borders use the rounded-box SDF `br_sdf(ax, ay, hx, hy, rc)` (ax = |lx|, ay = |ly|, inner half-extents hx/hy, corner radius rc).
3. **Roughness.** When Roughness > 0: `sd += (n - 0.5) * (roughness/100) * 0.16 * min(width, height) * scale`, where `n = 0.65 * noise2(lx*0.07, ly*0.07, seed) + 0.35 * noise2(lx*0.19, ly*0.19, seed + 17)` is deterministic two-octave value noise (about +/-8% of the short side at 100). Seed = 7 when Randomize is off; `mod(floor(frame), 997) * 37 + 11` when Randomize is on (the pattern changes per frame deterministically).
4. **Softness.** Feather width `f = (softness/100) * 0.12 * min(width, height) * scale + f_extra` (`f_extra` = 0 except Soft Vignette: `0.09 * min(width, height) * scale`). Coverage = `smoothstep(-f, f, sd)` when `f > 0.0005`, else `step(0, sd)` (crisp edge).
5. **Invert** (when coverage > 0): border RGB becomes `1 - RGB`; border alpha is unchanged.
6. **Compositing.** With `ca = clamp(coverage * border_alpha, 0, 1)` the border is placed over the premultiplied source: `out_rgb = border_rgb * ca + src_rgb * (1 - ca)`, `out_a = ca + src_a * (1 - ca)`.
7. **Mix with Original**: `out = mix(out, source, mix_with_original / 100)`; 0 = fully bordered, 100 = original source. At 100 the shader early-outs with zero work.

## Border types (clean-room style table)

`M = min(width, height)`, `s = Scale / 100`; every premade thickness below is multiplied by `s`.

| Type | Base thickness / shape | Colour | Signed distance sd |
| --- | --- | --- | --- |
| Custom | `T = Size% * M * s` rectangular border | Color parameter (RGB + alpha) | `br_sdf(|lx|, |ly|, W/2 - T, H/2 - T, 0)` |
| Black Matte | `T = 0.08 M s` rectangular | black, opaque | same rectangle |
| White Matte | `T = 0.08 M s` rectangular | white, opaque | same rectangle |
| Soft Vignette | base 24% of M, elliptical radial falloff, intrinsic feather 9% of M | black, opaque | `(rn - (1 - tf)) * M` with `rn = hypot(lx/(W/2), ly/(H/2)) / sqrt(2)` (0 centre, 0.707 at edge midpoints, 1 at corners) and `tf = clamp(T / (0.7071 M), 0, 1)` |
| Rounded Corners | `T = 0.07 M s`, corner radius `min(0.16 M s, inner half extents)` | black, opaque | rounded-box SDF with hx = W/2 - T, hy = H/2 - T |
| Double Line | bands at edge distance `e in [0, 0.35T]` and `[0.65T, T]`, `T = 0.10 M s` | white, opaque | `max(0.35T - e, min(T - e, e - 0.65T))` |
| Film Frame | `T = 0.05 M s`, bottom border `1.8T`, gate corner radius `0.04 M s` | black, opaque | asymmetric rounded-box SDF (centre shifted up by `(T - 1.8T)/2`, half height `H/2 - (T + 1.8T)/2`) |
| Polaroid | `T = 0.06 M s`, bottom border `3.5T` | off-white (0.9608, 0.9608, 0.9412), opaque | asymmetric rectangular SDF, same centre shift formula |
| Postage Stamp | `T = 0.09 M s`, scalloped inner edge amplitude `0.42T`, period `0.8T` | white, opaque | `T - edge - 0.42T * (0.5 + 0.5 * cos(2*pi * along / period))`, `along = ly` near left/right edges else `lx` |
| Torn Edge | `T = 0.08 M s`, intrinsic noise displacement `+/-5% M s` (two-octave noise, seeds +5/+9) | paper (0.949, 0.918, 0.847), opaque | `T - edge + tn` |
| Inset Line | inset `in = 0.55T`, line width `w = 0.14T`, `T = 0.09 M s` | white, opaque | `min(edge - in, in + w - edge)` (band `edge in [in, in+w]`) |
| Grunge Edge | `T = 0.09 M s`, intrinsic noise displacement `+/-8% M s` (two-octave noise, seeds +3/+23) | black, opaque | `T - edge + gd` |

**Orientation**: 90/270-degree steps swap the local x/y axes. Symmetric styles look identical at 0 and 180 degrees (and square frames are unchanged by 90/270); asymmetric styles (Polaroid, Film Frame) carry their thicker bottom side clockwise with each 90-degree step (at 90 degrees it sits on the left side of the frame).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| type | enum | "Custom" | Custom, Black Matte, White Matte, Soft Vignette, Rounded Corners, Double Line, Film Frame, Polaroid, Postage Stamp, Torn Edge, Inset Line, Grunge Edge | Border style (11 pre-made + Custom). |
| orientation | enum | "0 degrees" | 0 degrees, 90 degrees, 180 degrees, 270 degrees | 90-degree steps rotating the border. |
| invert | bool | false | bool | Invert border RGB colour (1 - RGB). |
| size | float | 8 | 0..50 (% of short side) | Border thickness for Custom only. |
| color | color | "#000000" | colour | Border colour (RGB + alpha) for Custom only. |
| roughness | float | 0 | 0..100 (%) | Two-octave value-noise displacement of the inner border edge. |
| softness | float | 0 | 0..100 (%) | Feather width `0.12 * M * s * softness/100`; 0 = crisp edge. |
| randomize | bool | false | bool | Re-seeds the roughness noise per frame (deterministic, frame-based). |
| scale | float | 100 | 0..300 (%) | Scales border thickness, noise displacement and feather widths. |
| rotate | float | 0 | -180..180 (degrees) | Free rotation, positive clockwise, added to Orientation. |
| mix_with_original | float | 0 | 0..100 (%) | 0 = fully bordered, 100 = original source. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Host-only renderer preference; no-op in NinoCut. |

## Output and inputs

- No extra inputs; reads only the implicit source. Output is `"formats": ["rgba8"], "dimensions": "same"` (premultiplied RGBA8).
- Label "Size" is honoured only when `type` is `Custom` (per the documented control note); pre-made styles ignore Size and Color.

## Caps, approximations and fuel

- **Style approximations**: the 11 pre-made border patterns and their names are clean-room designs (the vendor documents only that 11 pre-made choices exist). They are direct-math shapes (rectangles, rounded boxes, bands, cosine scallops, value-noise edges), not bitmap overlays.
- **Roughness/Torn/Grunge noise**: deterministic `noise2` value noise evaluated in local pixel coordinates with fixed frequencies (0.045/0.06/0.07/0.11/0.17/0.19 cycles per pixel); there is no texture lookup and no ambient randomness. Randomize changes the seed from frame number only.
- **Caps**: Size 0..50%, Roughness/Softness 0..100, Scale 0..300%, Rotate -180..180 deg, Mix 0..100. Thickness 0 makes Custom/Inset Line/Double Line geometry vanish (no border).
- **GPU Rendering** is accepted for control parity but is a no-op (shader math is f32, output is RGBA8).
- **Fuel**: pixels evaluate rotation trig and the selected style's direct math; the source is sampled (4 nearest reads) only when coverage > 0.0005. Roughness adds 2 `noise2` calls per pixel when > 0; Torn Edge and Grunge Edge add 2 `noise2` calls only for that style. Mix with Original = 100 early-outs with zero work. No blur taps or extra passes, so even 1920x1080 with roughness stays far inside the host fuel budget.

## Defaults (clean-room choices)

type = Custom, orientation = 0 degrees, invert = false, size = 8, color = #000000, roughness = 0, softness = 0, randomize = false, scale = 100, rotate = 0, mix_with_original = 0, gpu_rendering = Default. The consulted official documentation does not state numeric defaults or ranges.

## Presets

- `black_matte`: Black Matte.
- `white_matte`: White Matte.
- `custom_red_frame`: Custom, Size 6, Color #b02020.
- `custom_gold_soft`: Custom, Size 5, Color #d4af37, Roughness 20, Softness 60.
- `soft_vignette_dark`: Soft Vignette, Softness 40.
- `rounded_frame`: Rounded Corners, Scale 120.
- `film_frame`: Film Frame.
- `polaroid_rotated`: Polaroid, Orientation 90 degrees.
- `postage_stamp_grunge`: Postage Stamp, Roughness 25.
- `torn_paper`: Torn Edge, Roughness 40, Softness 10.
- `grunge_heavy`: Grunge Edge, Roughness 60.
- `double_line`: Double Line, Scale 110.
- `inset_line`: Inset Line.
