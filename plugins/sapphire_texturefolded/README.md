# TextureFolded

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturefolded` (catalog `fx-sapphire-texturefolded`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureFolded). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Creates a folded-cloth or liquid-like abstract texture. A low-frequency fBm field of Fold Octaves value noise drives a circular fold displacement whose angle is `radians(Fold Amp) * (2*F - 1)`; the displacement is applied to the domain of the main fBm noise field, so folds bend and mirror the texture smoothly. Fold Start and Fold Speed animate the folding field automatically while Shift translates the texture. The result is toned with Pre Scale/Offset, a five-stop colour ramp, Scale Lights/Offset Darks/Hue Shift/Saturation, then combined with Background and an optional mask. Same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension. `Shift` moves the base texture; `Fold Start + Fold Speed * time` moves the folding field (frame units).
- **Fold field**: `Fold Octaves` (1..10) layers of `noise2` at `Fold Freq` (frequency-clamped so the finest fold octave keeps ~2 px wavelength; Rel X applies horizontally), halving amplitude and doubling frequency, are normalised and contrast-expanded to `F` in 0..1. When `Fold Amp` is 0 the fold field is skipped as an early-out.
- **Circular fold warp**: signed fold noise `s = 2F - 1` sets `theta = radians(Fold Amp) * s`. The domain displacement is `(0.85 * (cos(theta) - 1), 0.85 * sin(theta))` in base cell units; `theta = 0` at Fold Amp 0 gives zero displacement, while non-zero angles fold the base domain around circular arcs, producing cloth-like creases and liquid swirls.
- **Base fBm**: `Octaves` (1..10) layers of 2D value noise at `Frequency * Rel X` / `Frequency` (base frequency clamped so the finest octave keeps >= ~2 px wavelength), evaluated at the displaced coordinates with halving amplitude and doubled frequency. Sum is normalised and contrast-expanded by `(n - 0.5) * 1.9 + 0.5`.
- **Tone / colour**: scalar -> Pre Scale Lights, Pre Offset Darks (`t += PreOffsetDarks * (1 - t)`) -> five-stop ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, scaled by Brightness1; Offset0 added to Color0) -> Scale Lights -> Offset Darks (`OffsetDarks * (1 - luma)`) -> Hue Shift (revolutions around neutral axis) -> Saturation (about Rec.709 luma, -2..8).
- **Combine / opacity / mask**: Background (optional `background` input, else source) scaled by Bg Brightness; Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity and Output Opacity as documented; optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends with the Source clip. RGBA8 output is premultiplied.

## Controls

34 typed parameters across groups `Pattern`, `Fold`, `Fold Animation`, `Transform`, `Pre Tone`, `Colour Ramp`, `Tone`, `Composite`, `Alpha`, `Mask`; optional inputs `background` (role background) and `mask` (role matte); output `rgba8` same dimensions, premultiplied. Parameter values outside the listed bounds are clamped internally.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 4 | 0.01..100 | Pattern | Spatial frequency of the base texture; increase to zoom out, decrease to zoom in. Default 4, range 0.01..100; internally clamped so the finest octave keeps ~2 px wavelength. |
| `frequency_rel_x` | Frequency Rel X | float | 1 | 0.01..100 | Pattern | Relative horizontal frequency of the base texture; increase to stretch it vertically or decrease to stretch it horizontally. Default 1, range 0.01 or greater. |
| `octaves` | Octaves | int | 1 | 1..10 | Pattern | Number of summed base noise layers; each octave doubles frequency and halves amplitude. Default 1, range 1..10. |
| `seed` | Seed | float | 0.432 | 0..10000 | Pattern | Deterministic noise seed; different values give different folded patterns, the same value repeats identically. Default 0.432. |
| `fold_amp` | Fold Amp | float | 72 | -1440..1440 | Fold | Angle of the folding distortions in degrees; 0 disables the folding warp so the texture is plain fBm. Default 72; clean-room bounded +-1440. |
| `fold_freq` | Fold Freq | float | 0.5 | 0.01..100 | Fold | Frequency of the noise that drives the folding distortions. Default 0.5, range 0.01 or greater; internally clamped so the finest fold octave keeps ~2 px wavelength. |
| `fold_octaves` | Fold Octaves | int | 1 | 1..10 | Fold | Number of octaves of noise used for the folding distortions. Default 1, range 1..10. |
| `fold_start` | Fold Start | vec2 | [0, 0] | — | Fold Animation | Offset of the folding effect in frame units (1 = smaller frame dimension). Default [0, 0]; clean-room bounded +-100. |
| `fold_speed` | Fold Speed | vec2 | [1, 0] | — | Fold Animation | Speed of the animated folding effect in frame units per second; if non-zero the folding pattern undulates automatically. Default [1, 0]; clean-room bounded +-32. |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units; no repeating units or seams occur. Default [0, 0]; clean-room bounded +-100. |
| `pre_scale_lights` | Pre Scale Lights | float | 1 | 0..8 | Pre Tone | Scales the noise pattern before applying the colour ramp. Default 1. |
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
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

6 presets: `classic_folded`, `silk_drape`, `molten_skin`, `arctic_liquid`, `rose_velvet`, `screen_folded_overlay`.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_folded` | Documented Sapphire defaults: 4-cycle 1-octave noise folded by 72 degrees at Fold Freq 0.5, drifting right at 1 frame unit/s, monochrome Color0 black to Color1 white, Texture Only. | all documented defaults |
| `silk_drape` | Soft lavender silk with a gentler 38 degree fold, two fold octaves at low frequency, three base octaves and all mid stops enabled. | `{"frequency":3,"octaves":3,"fold_amp":38,"fold_freq":0.28,"fold_octaves":2,"fold_speed":[0.35,0.1],"color0":[0.05,0.02,0.08],"color1":[0.95,0.82,1],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.8,0.62,0.9],"mid_color2":[0.45,0.28,0.6],"mid_color3":[0.2,0.1,0.32],"brightness1":1.05,"saturation":1.15,"seed":0.52}` |
| `molten_skin` | Hot orange-gold folded liquid with deeper 110 degree folds, energetic diagonal fold drift and boosted saturation. | `{"frequency":5,"octaves":3,"fold_amp":110,"fold_freq":0.7,"fold_octaves":2,"fold_speed":[0.6,-0.2],"color0":[0.06,0,0],"color1":[1,0.88,0.45],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.95,0.62,0.18],"mid_color2":[0.65,0.22,0.05],"mid_color3":[0.3,0.05,0],"scale_lights":1.15,"saturation":1.35,"seed":0.73}` |
| `arctic_liquid` | Cool ice-blue folded fabric with four base octaves, three fold octaves and slightly negative Offset Darks for deeper contrast. | `{"frequency":2.5,"octaves":4,"fold_amp":55,"fold_freq":0.4,"fold_octaves":3,"fold_speed":[0.2,0.35],"color0":[0.01,0.03,0.07],"color1":[0.8,0.97,1],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.55,0.82,0.95],"mid_color2":[0.22,0.5,0.68],"mid_color3":[0.06,0.2,0.34],"offset_darks":-0.03,"seed":0.31}` |
| `rose_velvet` | Dusty rose velvet with stronger 88 degree folds, higher fold frequency, opposing drift and boosted colour. | `{"frequency":4.5,"octaves":2,"fold_amp":88,"fold_freq":0.8,"fold_octaves":1,"fold_speed":[-0.5,0.25],"color0":[0.08,0.01,0.03],"color1":[1,0.78,0.82],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.9,0.52,0.6],"mid_color2":[0.55,0.22,0.3],"mid_color3":[0.25,0.06,0.12],"brightness1":1.1,"saturation":1.25,"seed":0.9}` |
| `screen_folded_overlay` | Pale folded cloth screened over the source/background as an opaque overlay with slightly reduced background brightness. | `{"fold_amp":60,"fold_freq":0.45,"fold_speed":[0.3,0.2],"combine":"Screen","bg_brightness":0.85,"output_opacity":"All Opaque","color0":[0,0,0],"color1":[0.95,0.95,1]}` |

## Cost, fuel and approximations

- The vendor's folding distortion equations are unpublished; the circular `(cos(theta)-1, sin(theta))` displacement driven by a signed fBm fold field is a clean-room definition consistent with the documented Fold Amp/Freq/Octaves/Start/Speed controls.
- **Cost / fuel:** 3 mask passes plus the final shader (4 units). Per pixel the shader performs `Fold Octaves + Octaves` 2D value-noise calls (default 2, maximum 20; Fold Amp 0 skips the fold field) plus closed-form trig/ramp/grade arithmetic. The 1.8.0 budget (200M + 1024 fuel/pixel, cap 2B) easily covers defaults; only maximum octave counts on very large frames are heavy.
- Ranges documented as any / 0 or greater are capped (Frequency 0.01..100, Frequency Rel X 0.01..100, Fold Amp +-1440, Fold Freq 0.01..100, Fold Start +-100, Fold Speed +-32, Shift +-100, Brightness1/PreScale/ScaleLights/BgBrightness 0..8, Offset0/OffsetDarks as listed, Hue Shift +-8, Saturation -2..8) for numeric stability; internal clamps mirror them.
- No on-screen widgets exist; all documented effect controls plus the shared NinoCut `use_mask` toggle, Input/Output Opacity, Combine and Mask controls are exposed. `Frequency` and `Fold Freq` are additionally bounded by frame size and octave counts so the finest octaves keep ~2 px wavelength.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and `--out ... --no-package`) for this suite; CLI renders are intentionally not run in this repo. Fuel figures above are analytic bounds, not measured timings.
