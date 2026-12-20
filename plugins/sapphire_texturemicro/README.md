# TextureMicro

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturemicro` (catalog `fx-sapphire-texturemicro`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureMicro). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Creates a fine-grained, boiling micro texture. A bounded 3D-noise fBm (up to 12 octaves) with anisotropic horizontal stretching is evaluated at frame-normalised coordinates with time-dependent z evolution; Details controls both octave persistence and the boiling rate of higher octaves while Boil Speed and Shift Speed drive animation. A Threshold removes dark values below the cut, after which the standard five-stop ramp, grade, Background/Combine, Opacity and Mask pipeline finish the image. Same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension; shifted by `Shift Start + Shift Speed * time` in frame units. Horizontal frequency is multiplied by `Frequency Rel X` (default 0.6 stretches features slightly horizontally).
- **Bounded 3D fBm**: `Octaves` (1..12) layers of deterministic `noise3` with frequency doubling. `Frequency` is clamped to `min(Frequency, 0.5 * minDim / 2^(Octaves-1))` so the finest octave keeps ~2 px wavelength and does not alias. Amplitude persistence is `0.5 + 0.3 * Details` (0.5 smooth at Details 0 up to 0.8 noisy at Details 1); the amplitude sum is normalised.
- **Boiling / Details**: time z is `time * BoilSpeed * (0.25 + 1.15 * Details * octave/(Octaves-1)) + octave*5.37`; higher octaves boil faster at larger Details, and Boil Speed 0 freezes evolution. The normalised noise is contrast-expanded by `(n - 0.5) * 2.05 + 0.5` and clamped 0..1.
- **Threshold**: `thr = clamp(Threshold, 0, 1.5)`. For `thr < 0.999`, `cut = clamp((n - thr) / (1 - thr), 0, 1)` and `t = cut^2 * (3 - 2*cut)` (smoothstep); for `thr >= 0.999`, `t = 0`. Values below Threshold therefore clamp to black while the remainder spreads smoothly to 0..1, giving a darker, more intense texture.
- **Tone / colour**: scalar -> Pre Scale Lights, Pre Offset Darks (`t += PreOffsetDarks * (1 - t)`) -> five-stop ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, scaled by Brightness1; Offset0 added to Color0) -> Scale Lights -> Offset Darks (`OffsetDarks * (1 - luma)`) -> Hue Shift (revolution rotation around neutral) -> Saturation (about Rec.709 luma, -2..8).
- **Combine / opacity / mask**: Background (optional `background` input, else source) scaled by Bg Brightness; Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity and Output Opacity as documented; optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends with the Source clip. RGBA8 output is premultiplied.
- **Show Shift Start**: UI-only AE/Premiere widget toggle accepted for control-table compatibility; NinoCut has no on-screen widgets, so it has no pixel effect.

## Controls

34 typed parameters across groups `Pattern`, `Animation`, `Transform`, `Tone`, `Pre Tone`, `Colour Ramp`, `Composite`, `Alpha`, `Mask`; optional inputs `background` (role background) and `mask` (role matte); output `rgba8` same dimensions, premultiplied. Parameter values outside the listed bounds are clamped internally.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 1 | 0.01..100 | Pattern | Spatial frequency of the texture; increase to zoom out, decrease to zoom in. Default 1, range 0.01..100; internally clamped so the finest octave keeps ~2 px wavelength at high Octaves. |
| `frequency_rel_x` | Frequency Rel X | float | 0.6 | 0.01..100 | Pattern | Relative horizontal frequency of the texture; increase to stretch it vertically or decrease to stretch it horizontally (stretch 1/RelX). Default 0.6, range 0.01 or greater. |
| `octaves` | Octaves | int | 12 | 1..12 | Pattern | Number of summed noise layers; each octave doubles frequency and scales amplitude by the Details-dependent persistence. Default 12, range 1..12. |
| `seed` | Seed | float | 0.234 | 0..10000 | Pattern | Deterministic noise seed; different values give different micro textures, the same value repeats identically. Default 0.234. |
| `details` | Details | float | 0.43 | 0..1 | Pattern | Increases or decreases fine detail: lower values make a smoother texture (faster amplitude falloff, slower high-octave boiling), higher values give a more high-frequency, noisy look and faster high-octave evolution. Default 0.43, range 0..1. |
| `boil_speed` | Boil Speed | float | 1 | -32..32 | Animation | Speed of the 3D-noise time evolution of the texture; zero gives no boiling at all. Default 1; clean-room bounded +-32. |
| `shift_start` | Shift Start | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension); no seams occur. Default [0, 0]; clean-room bounded +-100. |
| `shift_speed` | Shift Speed | vec2 | [0, 0] | — | Transform | Translation speed of the texture in frame units per second; effective shift is Shift Start + Shift Speed * time. Default [0, 0]; clean-room bounded +-64. |
| `threshold` | Threshold | float | 0.35 | 0..4 | Tone | Values below this level are clamped to black; increase for a darker, more intense texture. Default 0.35, documented range 0 or greater; clean-room bounded 0..4 (levels >= 1 give black after the internal 0..1 noise normalisation). |
| `pre_scale_lights` | Pre Scale Lights | float | 1 | 0..8 | Pre Tone | Scales the thresholded noise pattern before applying the colour ramp. Default 1. |
| `pre_offset_darks` | Pre Offset Darks | float | 0 | -8..8 | Pre Tone | Offsets the darker regions of the noise pattern before applying the colour ramp, weighted by (1 - scalar). Default 0; clean-room bounded +-8. |
| `brightness1` | Brightness1 | float | 1 | 0..8 | Colour Ramp | Scales the brightness of Color1; increase for more contrast. Default 1. |
| `color1` | Color1 | color | [1, 1, 1] | — | Colour Ramp | Colour of the brighter parts of the texture (top ramp stop at scalar 1). Default rgb [1, 1, 1]. |
| `mid_color1_enable` | Mid Color1 Enable | bool | off | — | Colour Ramp | Enables Mid Color1, the darker mid stop at scalar 0.75. Default off. |
| `mid_color1` | Mid Color1 | color | [0.7, 0.7, 0.7] | — | Colour Ramp | Darker mid colour between Color0 and Color1 (position 0.75). Default rgb [0.7, 0.7, 0.7]. |
| `mid_color2_enable` | Mid Color2 Enable | bool | off | — | Colour Ramp | Enables Mid Color2 at scalar 0.5. Default off. |
| `mid_color2` | Mid Color2 | color | [0.5, 0.5, 0.5] | — | Colour Ramp | Mid colour between Color0 and Color1 (position 0.5). Default rgb [0.5, 0.5, 0.5]. |
| `mid_color3_enable` | Mid Color3 Enable | bool | off | — | Colour Ramp | Enables Mid Color3, the lighter mid stop at scalar 0.25. Default off. |
| `mid_color3` | Mid Color3 | color | [0.2, 0.2, 0.2] | — | Colour Ramp | Lighter mid colour between Color0 and Color1 (position 0.25). Default rgb [0.2, 0.2, 0.2]. |
| `color0` | Color0 | color | [0, 0, 0] | — | Colour Ramp | Colour of the darker parts of the texture (bottom ramp stop at scalar 0). Default rgb [0, 0, 0]. |
| `offset0` | Offset0 | float | 0 | -8..8 | Colour Ramp | Adds this value to Color0; decrease to a negative value for more contrast. Default 0; clean-room bounded +-8. |
| `scale_lights` | Scale Lights | float | 1 | 0..8 | Tone | Scales the RGB result after the colour ramp is applied. Default 1. |
| `offset_darks` | Offset Darks | float | 0 | -8..2 | Tone | Adds this gray value to the darker regions of the result (weighted by 1 - luma); negative increases contrast. Default 0, range -8..2. |
| `hue_shift` | Hue Shift | float | 0 | -8..8 | Tone | Shifts the hue in revolutions (red to green to blue to red = 1), rotating RGB around the neutral axis. Default 0. |
| `saturation` | Saturation | float | 1 | -2..8 | Tone | Scales colour saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, range -2..8. |
| `show_shift_start` | Show Shift Start | bool | on | — | Transform | AE/Premiere on-screen widget toggle for adjusting Shift Start; accepted for source compatibility and ignored in NinoCut (no on-screen widgets), so it has no pixel effect. Default on. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

6 presets: `classic_micro`, `static_etching`, `boiling_mercury`, `gold_dust`, `magenta_static`, `screen_micro_opaque`.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_micro` | Documented Sapphire defaults: 1-cycle 12-octave 3D micro noise at Rel X 0.6, Details 0.43, Boil Speed 1, Threshold 0.35, monochrome Color0 black to Color1 white, Texture Only. | all documented defaults |
| `static_etching` | Frozen low-detail etching with ten octaves at higher Frequency, dark gray-to-warm-white ramp and desaturated tone. | `{"details":0.1,"boil_speed":0,"octaves":10,"threshold":0.3,"frequency":2.5,"color0":[0.04,0.04,0.05],"color1":[0.95,0.9,0.8],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.8,0.75,0.65],"mid_color2":[0.5,0.46,0.4],"mid_color3":[0.22,0.2,0.17],"saturation":0.3,"scale_lights":1.1}` |
| `boiling_mercury` | Fast-boiling high-detail silver-blue micro texture with a lower Threshold and all cool mid stops. | `{"details":0.9,"boil_speed":2.2,"octaves":12,"frequency":1.4,"threshold":0.22,"color0":[0.02,0.03,0.06],"color1":[0.9,0.97,1],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.68,0.82,0.9],"mid_color2":[0.33,0.48,0.6],"mid_color3":[0.1,0.17,0.28],"brightness1":1.1,"saturation":0.6,"scale_lights":1.15}` |
| `gold_dust` | Fine golden micro-grain with ten octaves at Frequency 6, a high Threshold for sparse bright flecks and warm mid stops. | `{"frequency":6,"octaves":10,"details":0.75,"boil_speed":0.6,"threshold":0.48,"color0":[0.02,0,0],"color1":[1,0.85,0.45],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.9,0.65,0.25],"mid_color2":[0.55,0.3,0.06],"mid_color3":[0.22,0.08,0],"scale_lights":1.25,"saturation":1.3}` |
| `magenta_static` | Mid-speed magenta and violet micro-static with eight octaves, additional hue shift and boosted saturation. | `{"frequency":3.2,"octaves":8,"details":0.55,"boil_speed":1.4,"threshold":0.3,"color0":[0.04,0,0.07],"color1":[1,0.65,0.9],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.85,0.45,0.78],"mid_color2":[0.45,0.15,0.5],"mid_color3":[0.16,0.04,0.25],"hue_shift":0.03,"saturation":1.35}` |
| `screen_micro_opaque` | Cool white micro texture screened over the source/background as an opaque overlay. | `{"combine":"Screen","bg_brightness":0.8,"output_opacity":"All Opaque","threshold":0.28,"details":0.5,"color0":[0,0,0],"color1":[0.9,0.95,1],"scale_lights":1.05}` |

## Cost, fuel and approximations

- The vendor's unpublished micro-noise kernel is approximated by deterministic frame-normalised 3D value-noise fBm with Details-dependent persistence/boiling and a smoothstep threshold remap.
- **Cost / fuel:** 3 mask passes plus the final shader (4 units). Per pixel exactly `Octaves` 3D value-noise calls (default and maximum 12) plus closed-form ramp/grade/composite arithmetic. The 1.8.0 budget (200M + 1024 fuel/pixel, cap 2B) makes moderate frames fine, but 4K frames at 12 octaves are the heaviest case; lower Octaves if fuel is exhausted.
- Ranges documented as any / 0 or greater are capped (Frequency 0.01..100, Frequency Rel X 0.01..100, Octaves 1..12, Seed 0..10000, Boil Speed +-32, Shift Start +-100, Shift Speed +-64, Threshold 0..4 internally clamped 0..1.5, PreScale/Brightness1/ScaleLights/BgBrightness 0..8, Offset0/OffsetDarks as listed, Hue Shift +-8, Saturation -2..8) for numeric stability; internal clamps mirror them.
- `Show Shift Start` is a documented AE/Premiere on-screen widget toggle with no renderer-independent meaning; it is accepted and ignored. `Frequency` is bounded by frame size and Octaves so the finest octave keeps ~2 px wavelength.
- No on-screen widgets exist; all documented effect controls plus the shared NinoCut `use_mask` toggle, Input/Output Opacity, Combine and Mask controls are exposed.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and `--out ... --no-package`) for this suite; CLI renders are intentionally not run in this repo. Fuel figures above are analytic bounds, not measured timings.
