# Clouds

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_clouds` (catalog `fx-sapphire-clouds`, vendor Boris FX Sapphire 2027, category Fractal Clouds, plug-in id S_Clouds, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Clouds generates an opaque procedural cloud texture and optionally combines it with a background clip (optional `background` input, or the implicit source layer when omitted) using Clouds Only, Mult, Add, Screen, Difference or Overlay.

### Noise and animation (clean-room)

- **Coordinates**: frame-centred, normalised by `min(width, height)` (smaller frame dimension = 1).
- **Frequency**: base spatial frequency in cycles per smaller frame dimension. Documented as clamped internally so grain is never smaller than a few pixels: the effective base frequency is `min(Frequency, 0.5 * minDim / 2^(Octaves - 1))`, which keeps the finest octave at a wavelength of at least 2 pixels. Frequency Rel X multiplies only the horizontal coordinate (`Frequency Rel X` = 0.4 makes clouds 2.5x wider horizontally).
- **Octaves** (1..10): octave `i` uses `noise2(qx, qy, seed + i*17.31)` (or `noise3(qx, qy, z_i, seed + i*17.31)` when Boiling Mode is on), frequency `f * 2^i`, amplitude `0.5^i`; the sum is divided by the total amplitude. `seed = Seed * 53 + 3`.
- **Shift Start / Shift Speed**: `sx = ShiftStart.x + ShiftSpeed.x * time`, `sy` likewise; coordinates are translated by `(sx, sy)` in frame units before frequency scaling, so the procedural texture moves without seams or repetition.
- **Boiling Mode**: adds a time-driven third noise dimension `z_i = time * BoilSpeed * (0.35 + 1.3 * BoilDetails * i / max(Octaves - 1, 1)) + i * 7.3`, so the clouds evolve smoothly instead of only translating. Boil Details 0 evolves all octaves together (smooth), 1 evolves high-frequency octaves fastest (noisy). Boil Details and Boil Speed have no effect when Boiling Mode is off.
- **Contrast**: value-noise fBm clusters near 0.5, so the normalised noise is expanded as `n = clamp((n0 - 0.5) * 1.9 + 0.5, 0, 1)`.

### Tone and colour (clean-room)

- **Pre Scale Lights**: `n = n * PreScaleLights`. **Pre Offset Darks**: `n = n + PreOffsetDarks * (1 - clamp(n, 0, 1))`. The result is clamped to 0..1 and used as ramp position `t`.
- **Colour ramp**: stops at fixed positions: Color0 (0) with `Offset0` added to all channels, optional Mid Color3 (0.25), optional Mid Color2 (0.5), optional Mid Color1 (0.75), Color1 (1) scaled by `Brightness1`. Disabled mid stops are skipped so interpolation runs directly between the neighbouring enabled stops. Piecewise-linear RGB interpolation.
- **Scale Lights**: multiplies RGB. **Offset Darks**: adds `OffsetDarks * (1 - clamp(luma, 0, 1))` gray to RGB, where luma is Rec.709 of the current result.
- **Hue Shift**: rotates RGB around the neutral (1,1,1) axis by `HueShift * 360°` (1 revolution = red -> green -> blue -> red), preserving gray. **Saturation**: scales chroma around Rec.709 luma (-2..8; 0 is monochrome, negative inverts chroma). Result clamped to 0..1.

### Combine, opacity and mask

- **Background layer**: sampled from the optional `background` input when supplied, otherwise from the implicit source pixel. **Bg Brightness** multiplies it. **Input Opacity**: `Normal` unpremultiplies by alpha; `All Opaque` uses stored RGB as opaque; `As Premult` uses stored premultiplied RGB directly.
- **Combine** (straight channels, background = B, clouds = C): Clouds Only `C`; Mult `C*B`; Add `C+B`; Screen `C+B-C*B`; Difference `|C-B|`; Overlay `2*B*C` when `B < 0.5` else `1-2*(1-B)*(1-C)`. Clamped to 0..1.
- **Output Opacity**: `All Opaque` forces alpha 1; `Copy From Input` copies the source layer alpha (and Input Opacity All Opaque also yields alpha 1). RGB is premultiplied by the output alpha.
- **Mask** (optional `mask` input, active only when NinoCut `use_mask` is on and the input is present): mask makes a monochrome matte using **Mask Use** (Luma = Rec.709 of straight mask RGB; Alpha = mask alpha), blurs it with **Blur Mask** (Gaussian sigma in pixels, fixed normalised 5-tap separable kernel at offsets k*sigma, weights exp(-0.5*k²)), optionally inverts it, then interpolates `mix(Source, Result, M)` (white = clouds result, black = source).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 2 | 0.01..100 | Spatial frequency of the clouds; increase to zoom out, decrease to zoom in. Documented default 2, range 0.01 or greater; clean-room caps at 100 and clamps internally so the finest octave grain keeps a wavelength of roughly 2 pixels. |
| frequency_rel_x | float | 0.4 | 0.01..100 | Relative horizontal frequency of the texture. Increase to compress horizontally (clouds look stretched vertically) or decrease to stretch them horizontally. Default 0.4. |
| octaves | int | 8 | 1..10 | Number of summed noise layers; each octave doubles frequency and halves amplitude. Default 8, range 1..10. |
| seed | float | 0.234 | 0..10000 | Initialises the deterministic noise seed; different values give different clouds, the same value repeats identically. Default 0.234. |
| boiling_mode | bool | false | bool | When on, the clouds evolve (boil) smoothly over time using a third noise dimension. Default off. |
| boil_details | float | 0.55 | 0..1 | Amount of fine high-frequency detail in the boiling motion; 0 evolves all octaves together smoothly, 1 makes high-frequency octaves evolve faster and noisier. Default 0.55; only used when Boiling Mode is on. |
| boil_speed | float | 1 | -8..8 | Speed of cloud boiling over time; 0 gives no boiling. Default 1. Documented range any; clean-room caps at -8..8. |
| shift_start | vec2 | [0,0] | vec2 | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| shift_speed | vec2 | [0.5,0] | vec2 | Automatic translation speed of the texture in frame units per second, added as Shift Start + Shift Speed * time. Default [0.5, 0]. |
| pre_scale_lights | float | 1 | 0..8 | Scales the raw noise pattern before Pre Offset Darks and the colour ramp. Default 1. |
| pre_offset_darks | float | 0 | -8..8 | Offsets the darker regions of the noise pattern before the colour parameters: adds value * (1 - clamp(pattern, 0, 1)). Default 0. Documented range any; clean-room caps at -8..8. |
| brightness1 | float | 1 | 0..8 | Scales Color1 before the colour ramp; increase for more contrast. Default 1. |
| color1 | color | [1,1,1] | color | Color of the brighter parts of the texture (top stop of the ramp). Documented default rgb [1, 1, 1]. |
| mid_color1_enable | bool | false | bool | Turns the Mid Color1 stop on or off. Default off. |
| mid_color1 | color | [0.7,0.7,0.7] | color | Darker mid color stop placed at noise position 0.75 (between Color1 and Color0). Documented default rgb [0.7, 0.7, 0.7]; only used when Mid Color1 Enable is on. |
| mid_color2_enable | bool | false | bool | Turns the Mid Color2 stop on or off. Default off. |
| mid_color2 | color | [0.5,0.5,0.5] | color | Middle mid color stop placed at noise position 0.5. Documented default rgb [0.5, 0.5, 0.5]; only used when Mid Color2 Enable is on. |
| mid_color3_enable | bool | false | bool | Turns the Mid Color3 stop on or off. Default off. |
| mid_color3 | color | [0.2,0.2,0.2] | color | Lighter mid color stop placed at noise position 0.25 (between Color0 and Color2). Documented default rgb [0.2, 0.2, 0.2]; only used when Mid Color3 Enable is on. |
| color0 | color | [0,0,0] | color | Color of the darker parts of the texture (bottom stop of the ramp). Documented default rgb [0, 0, 0]. |
| offset0 | float | 0 | -4..4 | Adds this value to every channel of Color0; negative values increase contrast. Default 0. Documented range any; clean-room caps at -4..4. |
| scale_lights | float | 1 | 0..8 | Scales the result after the colours are applied. Default 1. |
| offset_darks | float | 0 | -8..2 | Adds this gray value to the darker regions of the result, weighted by (1 - luma); negative values increase contrast. Default 0, range -8..2. |
| hue_shift | float | 0 | -8..8 | Shifts the hue of the texture in revolutions (red to green to blue to red = 1). Default 0. Documented range any; clean-room caps at -8..8. |
| saturation | float | 1 | -2..8 | Scales color saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, range -2..8. |
| bg_brightness | float | 1 | 0..8 | Scales the Background layer brightness before combining with the clouds. Default 1. |
| combine | enum | "Clouds Only" | Clouds Only, Mult, Add, Screen, Difference, Overlay | How the cloud texture is combined with the Background (optional background input, else the source): Clouds Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Clouds Only. |
| input_opacity | enum | "Normal" | All Opaque, Normal, As Premult | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| output_opacity | enum | "Copy From Input" | All Opaque, Copy From Input | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| use_mask | bool | false | bool | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = clouds result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| mask_use | enum | "Luma" | Luma, Alpha | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| invert_mask | bool | false | bool | Invert the matte after blurring so the effect applies where the mask is black instead of white. Default off. |

All parameters except `boiling_mode`, `mid_color*_enable`, `combine`, `input_opacity`, `output_opacity`, `use_mask`, `mask_use` and `invert_mask` are animatable (Shift Start/Speed animate as vec2 channels). Documented "any" ranges are capped to finite slider bounds as noted in the table.

## Inputs

- **background** (optional, role background, `--effect-input background=<png>`): clip to combine the clouds with; falls back to the source when omitted.
- **mask** (optional, role matte, `--effect-input mask=<png>`): result/source blend matte, active only when `use_mask` is on.

## Presets

- `classic_clouds`: Documented Sapphire defaults: white-to-black fractal clouds, white clouds alone, drifting right at 0.5 per second.
- `dark_storm`: High-contrast slate storm clouds using all three mid stops.
- `nebula_color`: Boiling magenta-to-teal nebula screened over the source/background.
- `golden_sunset`: Warm amber-to-plum clouds overlaid on the source with a slow drift.
- `boiling_plasma`: Fast-boiling teal and violet plasma with strong saturation.
- `masked_composite`: Overlay clouds graded toward violet, blended through a mask input (supply --effect-input mask=...).
- `bg_multiply_mist`: Multiplies cloud mist with the optional background input (falls back to the source when omitted).

`masked_composite` expects `--effect-input mask=<png>`; `bg_multiply_mist` optionally uses `--effect-input background=<png>` and otherwise multiplies with the source.

## Cost, fuel and limits

- 3 rgba32f mask passes (mask prep + 5-tap separable mask blur, always executed: 15 scalar taps per pixel at most) + final shader. The shader runs `Octaves` (1..10) noise evaluations per pixel (noise2 or noise3 when boiling), colour ramp, grading, 4 optional background reads and 1 mask pass read. Zero user inputs are sampled by the cloud generator itself; the default path samples only source pixel + 4 channel reads when background is supplied/absent.
- With Octaves 10 and Boiling Mode on, the shader performs 10 three-dimensional noise calls per pixel; reduce Octaves if a very large frame exhausts the host fuel budget.
- **Verified fuel limits (NinoCut 1.8.0: 200M + 1024 fuel/pixel)**: all 8 renders (default + 7 presets) pass at 64x64 (fuel budget 204,194,304). Default/classic_clouds additionally verified at 160x90 (budget 214,745,600) and 128x72; boiling_plasma verified at 160x90; default measured fuel exhaustion at 192x108 (budget 221,233,664) with its 8-octave path.
- Clean-room approximations: the exact Sapphire noise basis, colour-ramp positions of the mid stops, fBm contrast expansion, boiling z-rate weighting, hue rotation matrix and mask-blur kernel are explicit clean-room definitions rather than Boris FX internals. Mocha/tracking, host preset browser and widget UI are not implemented. Output is RGBA8 premultiplied at source dimensions.
