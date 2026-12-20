# TextureRidges

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_textureridges` (catalog `fx-sapphire-textureridges`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureRidges, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Creates a procedural ridged noise texture with bright swirled bands. Each ridged-fractal pass sums Noise Octaves of deterministic 3D value noise (z driven by Boil Speed over time) at a frequency grown by Octave Freq Scale, folds the normalised noise into a ridge (1 - |2n - 1|) shaped by Inversion Threshold, and accumulates passes with Octave Gain. The scalar runs through Pre Scale/Offset, a five-stop ramp (Color2 -> optional Mid Color1/2/3 -> Color1), Scale Lights/Offset Darks, Hue Shift and Saturation, then combines with the Background (Noise Only/Mult/Add/Screen) and optional mask; same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension. `Shift Start + Shift Speed * time` translates the texture in frame units; three-dimensional noise z evolves as `time * Boil Speed * (0.35 + 0.35 * Noise Details + 0.15 * outer + 0.12 * inner) + offsets`, so the pattern boils smoothly over time.
- **Inner noise pass**: each ridged pass sums `Noise Octaves` (1..8) of `noise3` with halving amplitude, frequency doubled per octave, horizontal/vertical scale `Rel Freq X` / `Rel Freq Y`, and base frequency clamped so the finest octave grain stays >= ~2 px. The normalised sum gets contrast expansion `(n - 0.5) * 1.9 + 0.5` and is clamped to 0..1.
- **Ridge fold and Inversion Threshold**: `ridge = 1 - |2n - 1|` peaks where noise = 0.5. For positive Inversion Threshold t: `pass = smoothstep(1 - min(t, 1), 1, ridge)` (narrow bright bands); for negative t: `pass = 1 - smoothstep(1 - min(-t, 1), 1, ridge)` (narrow dark bands); t = 0 leaves the plain ridge.
- **Ridged fractal accumulation**: `Ridged Fractal Octaves` passes (1..8); pass o uses frequency `Frequency * Octave Freq Scale^o` and weight `Octave Gain^o`; the result is the weighted mean of pass values, clamped 0..1.
- **Tone / colour**: scalar t -> Pre Scale Lights, Pre Offset Darks (`t += PreOffsetDarks * (1 - t)`), clamp -> five-stop piecewise-linear ramp Color2 (0, darker parts) -> Mid Color1 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color3 (0.75, optional) -> Color1 (1, brighter parts). Note the documented defaults Color1 black / Color2 white produce dark-on-light ridges until colors are swapped.
- **Grade**: Scale Lights multiplies RGB; Offset Darks adds `OffsetDarks * (1 - luma)`; Hue Shift rotates RGB around the neutral axis by `HueShift * 360 deg`; Saturation scales chroma around Rec.709 luma (-2..8). Result clamped 0..1.
- **Combine / opacity / mask**: Background (optional `background` input, else source) scaled by Bg Brightness, combined with Noise Only / Mult / Add / Screen; Input Opacity and Output Opacity as documented; optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends with the Source clip.

## Controls

35 parameters (all animatable except enum/bool toggles and Show Frequency), optional inputs `background` (role background) and `mask` (role matte), output `rgba8` same dimensions. Parameter values outside the listed bounds are clamped internally as documented.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 1 | 0.001..100 | Pattern | Spatial frequency of the starting, lower-frequency swirls. Default 1, range 0.001 or greater. |
| `rel_freq_x` | Rel Freq X | float | 1 | 0..100 | Pattern | Scales the x frequency of the noise passes. Default 1 (internally at least 0.001). |
| `rel_freq_y` | Rel Freq Y | float | 1 | 0..100 | Pattern | Scales the y frequency of the noise passes. Default 1 (internally at least 0.001). |
| `noise_octaves` | Noise Octaves | int | 3 | 1..8 | Noise | How many octaves to generate in an individual noise pass. Default 3, range 1..8. |
| `noise_details` | Noise Details | float | 0.7 | 0..8 | Noise | Amount of fine detail in the individual noise passes; also speeds up boiling of higher octaves. Default 0.7. |
| `boil_speed` | Boil Speed | float | 1 | -32..32 | Noise | Speed at which the 3D noise pattern changes (boils) over time. Default 1; 0 freezes the evolution. |
| `ridged_fractal_octaves` | Ridged Fractal Octaves | int | 4 | 1..8 | Ridged Fractal | How many ridged noise passes at different frequencies are combined. Default 4, range 1..8. |
| `octave_freq_scale` | Octave Freq Scale | float | 1.5 | 0..8 | Ridged Fractal | Multiplier applied to the noise frequency between passes. Default 1.5. |
| `octave_gain` | Octave Gain | float | 0.8 | 0..2 | Ridged Fractal | Weight given to subsequent ridged passes (1.0 = equal contribution, 0 = only the first pass). Default 0.8, range 0..2. |
| `shift_start` | Shift Start | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| `shift_speed` | Shift Speed | vec2 | [0, 0.5] | — | Transform | Automatic translation speed in frame units per second; effective shift is Shift Start + Shift Speed * time. Default [0, 0.5]. |
| `pre_scale_lights` | Pre Scale Lights | float | 1 | 0..8 | Pre Tone | Scales the procedural scalar before the colour ramp. Default 1. |
| `pre_offset_darks` | Pre Offset Darks | float | 0 | -8..8 | Pre Tone | Offsets the darker regions of the procedural scalar (added as value * (1 - scalar)) before the colour ramp. Default 0. |
| `color1` | Color1 | color | [0, 0, 0] | — | Colour Ramp | Colour of the brighter parts of the texture (top ramp stop at scalar 1). Documented default rgb [0, 0, 0]. |
| `mid_color1_enable` | Mid Color1 Enable | bool | off | — | Colour Ramp | Enables Mid Color1, the darker mid stop at scalar 0.25. Default off. |
| `mid_color1` | Mid Color1 | color | [0.2, 0.2, 0.2] | — | Colour Ramp | Darker mid colour between Color2 and Color1 (position 0.25). Documented default rgb [0.2, 0.2, 0.2]. |
| `mid_color2_enable` | Mid Color2 Enable | bool | off | — | Colour Ramp | Enables Mid Color2 at scalar 0.5. Default off. |
| `mid_color2` | Mid Color2 | color | [0.5, 0.5, 0.5] | — | Colour Ramp | Mid colour between Color2 and Color1 (position 0.5). Documented default rgb [0.5, 0.5, 0.5]. |
| `mid_color3_enable` | Mid Color3 Enable | bool | off | — | Colour Ramp | Enables Mid Color3, the lighter mid stop at scalar 0.75. Default off. |
| `mid_color3` | Mid Color3 | color | [0.7, 0.7, 0.7] | — | Colour Ramp | Lighter mid colour between Color2 and Color1 (position 0.75). Documented default rgb [0.7, 0.7, 0.7]. |
| `color2` | Color2 | color | [1, 1, 1] | — | Colour Ramp | Colour of the darker parts of the texture (bottom ramp stop at scalar 0). Documented default rgb [1, 1, 1]. |
| `inversion_threshold` | Inversion Threshold | float | 0.7 | -2..2 | Ridged Fractal | How much each pass is inverted: positive values isolate narrow bright bands, negative values isolate narrow dark bands, 0 leaves the plain ridge. Default 0.7, range -2..2. |
| `scale_lights` | Scale Lights | float | 1 | 0..8 | Tone | Scales the RGB result after the colour ramp. Default 1. |
| `offset_darks` | Offset Darks | float | 0 | -8..2 | Tone | Adds this gray value to the darker regions of the result (weighted by 1 - luma); negative increases contrast. Default 0. |
| `hue_shift` | Hue Shift | float | 0 | -8..8 | Tone | Shifts the hue in revolutions (red to green to blue to red = 1), rotating RGB around the neutral axis. Default 0. |
| `saturation` | Saturation | float | 1 | -2..8 | Tone | Scales colour saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, documented range -2..8. |
| `seed` | Seed | float | 0.123 | 0..10000 | Pattern | Deterministic noise seed; different values give different textures, the same value repeats identically. Default 0.123. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Noise Only | Noise Only / Mult / Add / Screen | Composite | How the ridged texture is combined with the Background (optional background input, else the source): Noise Only ignores the background; Mult/Add/Screen blend the straight channels. Default Noise Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

6 presets: classic_ridges (documented defaults), glowing_cyan_ridges, magma_ridges, gold_on_navy, turbulent_detail, screen_ridge_overlay.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_ridges` | Documented Sapphire defaults: 4 ridged passes of 3 noise octaves, Inversion Threshold 0.7, Color1 black over Color2 white, drifted down at 0.5/s. | all documented defaults |
| `glowing_cyan_ridges` | Bright cyan ridges over deep navy with all three mid stops and boosted saturation. | `color2` = [0,0.02,0.05], `color1` = [0.75,1,1], `mid_color1_enable` = true, `mid_color2_enable` = true, `mid_color3_enable` = true, `mid_color1` = [0.05,0.35,0.45], `mid_color2` = [0.15,0.65,0.85], `mid_color3` = [0.45,0.9,1], `scale_lights` = 1.4, `saturation` = 1.3, `octave_gain` = 0.85 |
| `magma_ridges` | Molten orange-gold ridges on near-black with a slightly lower frequency and softer inversion. | `color2` = [0.03,0,0], `color1` = [1,0.85,0.5], `mid_color1_enable` = true, `mid_color2_enable` = true, `mid_color3_enable` = true, `mid_color1` = [0.35,0.02,0], `mid_color2` = [0.8,0.2,0.05], `mid_color3` = [1,0.55,0.15], `frequency` = 1.4, `inversion_threshold` = 0.55, `saturation` = 1.4, `scale_lights` = 1.1 |
| `gold_on_navy` | Gold ridged veins on navy with wider octave spacing and slightly negative Offset Darks. | `color2` = [0.02,0.03,0.1], `color1` = [1,0.88,0.55], `inversion_threshold` = 0.5, `offset_darks` = -0.05, `saturation` = 1.2, `octave_freq_scale` = 1.7, `seed` = 0.4 |
| `turbulent_detail` | Five noise octaves and five ridged passes with extra noise details and faster boiling. | `noise_octaves` = 5, `noise_details` = 2.5, `boil_speed` = 1.5, `ridged_fractal_octaves` = 5, `octave_gain` = 0.72, `inversion_threshold` = 0.6, `color2` = [0.02,0.02,0.06], `color1` = [0.8,0.9,1], `scale_lights` = 1.25 |
| `screen_ridge_overlay` | Warm bright ridges screened over the source/background as an opaque overlay. | `combine` = "Screen", `bg_brightness` = 0.9, `color2` = [0,0,0], `color1` = [1,0.9,0.8], `inversion_threshold` = 0.45, `output_opacity` = "All Opaque" |

## Cost, fuel and approximations

- **Cost / fuel:** 3 mask passes plus the final shader (4 units). The shader performs `Ridged Fractal Octaves * Noise Octaves` 3D value-noise calls per pixel (default 4 * 3 = 12; maximum 8 * 8 = 64) plus closed-form ramp/grade/composite arithmetic. Noise3 calls dominate fuel; defaults are heavier than a single 8-octave cloud fBm, so very large frames or high octave counts can exhaust the NinoCut 1.8.0 budget (200M + 1024 fuel/pixel, cap 2B); reduce Ridged Fractal Octaves or Noise Octaves when rendering large frames.
- **Approximations and clean-room caps:**
  - The official ridge fold, pass weighting and boiling functions are unpublished; the 1 - |2n - 1| ridge, smoothstep inversion shaping, weighted-mean accumulation and 3D value-noise boiling are clean-room definitions consistent with the documented control descriptions.
  - Octave Gain weights are normalised by the sum of weights (so Gain 1 gives equal contribution and Gain 0 uses only the first pass).
  - Ranges documented as 'any' / '0 or greater' are capped (Rel Freq 0..100, Noise Details 0..8, Octave Freq Scale 0..8, Shift +-100, Boil Speed +-32) for numeric stability; internal clamps mirror them.
  - No on-screen widgets exist; all documented effect controls plus shared Combine / Input Opacity / Output Opacity / Mask controls are exposed.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` / `Noise Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and build) in this repository. CLI renders are validated separately by the suite harness; fuel figures above are analytic cost bounds, not measured timings.
