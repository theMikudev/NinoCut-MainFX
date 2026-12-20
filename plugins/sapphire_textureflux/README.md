# TextureFlux

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_textureflux` (catalog `fx-sapphire-textureflux`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureFlux). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Produces a fluctuating liquid/cellular texture. A low-frequency 3D value-noise warp field is rotated, scaled by Bubble Amount and Bubble Smooth and applied to the domain of a bounded fBm noise field; Morph Speed and the Morph vector animate both domain drift and 3D noise z. A smooth bubble profile shapes positive amounts into dark cores with bright rims and negative amounts into bright blobs with dark edges. The scalar is optionally low-pass filtered analytically, goes through Pre Scale/Offset, a five-stop colour ramp, Scales/Offsets/Hue/Saturation, then combines with Background and an optional mask. Same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension; `Shift` translates the texture in frame units. `Morph Speed` and `Morph` add drift `0.25 * Morph * MorphSpeed * time` to the lookup coordinates and `z = 0.35 * MorphSpeed * time` drives 3D noise evolution.
- **Bubble warp**: two 3D value-noise samples (`w1`, `w2`) at 0.55x the base frequency (frequency-clamped) are centred at 0, rotated by `Rotate Warp Dir`, and scaled by `clamp(Bubble Amount * (0.35 + 1.3 * Bubble Smooth), -6, 6)`. The scaled vector displaces the base noise coordinates by `1.6 * warp`, bending the liquid cells and creating bubble-like curvature. Bubble Smooth 0.008..8 controls warp softness and profile rounding.
- **Wave fBm**: `Octaves` (1..10) layers of `noise3` with halving amplitude and doubled frequency at `(warped_x * Frequency * RelX, warped_y * Frequency)`; `Frequency` is bounded so the finest octave keeps ~2 px wavelength. z per octave is `z * (1 + 0.25*octave) + octave*9.3`. The normalised sum gets contrast expansion `(n - 0.5) * 1.9 + 0.5`.
- **Bubble shaping**: `bub = max(sin(pi * n), 0)^(1 / (1 + 0.9 * Bubble Smooth))`. Strength `s = clamp(|Bubble Amount|, 0, 1)`. For Bubble Amount >= 0, `shape = 1 - bub` (dark cores with bright rims); for negative amounts, `shape = bub` (bright bubble interiors with dark edges). The scalar is `mix(n, shape, s)`.
- **Filter**: when on, applies analytic low-pass smoothing `t = 0.5 + (t - 0.5) * 0.72` (contrast compression) with no neighbourhood sampling loop.
- **Tone / colour**: scalar -> Pre Scale Lights, Pre Offset Darks (`t += PreOffsetDarks * (1 - t)`) -> five-stop ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, scaled by Brightness1; Offset0 added to Color0) -> Scale Lights -> Offset Darks (`OffsetDarks * (1 - luma)`) -> Hue Shift (revolution rotation around neutral) -> Saturation (about Rec.709 luma, -2..8).
- **Combine / opacity / mask**: Background (optional `background` input, else source) scaled by Bg Brightness; Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity and Output Opacity as documented; optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends with the Source clip. RGBA8 output is premultiplied.

## Controls

35 typed parameters across groups `Pattern`, `Transform`, `Bubble`, `Morph`, `Pre Tone`, `Colour Ramp`, `Tone`, `Filter`, `Composite`, `Alpha`, `Mask`; optional inputs `background` (role background) and `mask` (role matte); output `rgba8` same dimensions, premultiplied. Parameter values outside the listed bounds are clamped internally.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 4 | 0.01..100 | Pattern | Spatial frequency of the texture; increase to zoom out, decrease to zoom in. Default 4, range 0.01..100; internally clamped so the finest octave keeps ~2 px wavelength. |
| `frequency_rel_x` | Frequency Rel X | float | 1 | 0.01..100 | Pattern | Relative horizontal frequency; increase to stretch the texture vertically, decrease to stretch it horizontally. Default 1, range 0.01 or greater. |
| `octaves` | Octaves | int | 2 | 1..10 | Pattern | Number of summed noise layers; each octave doubles frequency and halves amplitude. Default 2, range 1..10. |
| `seed` | Seed | float | 0.234 | 0..10000 | Pattern | Deterministic noise seed; different values give different fluxes, the same value repeats identically. Default 0.234. |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension); no seams occur. Default [0, 0]; clean-room bounded +-100. |
| `bubble_amount` | Bubble Amount | float | 1 | -8..8 | Bubble | Amplitude of warping applied to generate bubble shapes, and strength of the bubble profile. Positive values give dark bubble cores with bright rims; negative values generate brighter bubble shapes with dark edges. Default 1; clean-room clamp +-8 (profile strength saturates at |amount| = 1 while warp keeps growing). |
| `bubble_smooth` | Bubble Smooth | float | 0.25 | 0.008..8 | Bubble | Smooths the warping pattern and rounds the bubble profile by this amount; larger values widen the soft warp field and soften edges. Default 0.25, range 0.008 or greater (clean-room cap 8). |
| `rotate_warp_dir` | Rotate Warp Dir | float | 0 | -1440..1440 | Bubble | Rotates the direction of the warping in degrees; 180 gives an inverted twist. Default 0. |
| `morph_speed` | Morph Speed | float | 0.3 | -32..32 | Morph | Speed at which the underlying noise pattern undulates over time (3D noise z evolution plus Morph drift); 0 freezes the pattern. Default 0.3. |
| `morph` | Morph | vec2 | [0, 1] | — | Morph | Horizontal and vertical drift directions of the underlying noise when using Morph Speed, in frame units per morph cycle; clean-room clamped +-16. Default [0, 1]. |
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
| `color0` | Color0 | color | [0, 0.12, 0.15] | — | Colour Ramp | Colour of the darker parts of the texture (bottom ramp stop at scalar 0). Default rgb [0, 0.12, 0.15]. |
| `offset0` | Offset0 | float | 0 | -8..8 | Colour Ramp | Adds this value to Color0; decrease to a negative value for more contrast. Default 0; clean-room bounded +-8. |
| `scale_lights` | Scale Lights | float | 1 | 0..8 | Tone | Scales the RGB result after the colour ramp is applied. Default 1. |
| `offset_darks` | Offset Darks | float | 0 | -8..2 | Tone | Adds this gray value to the darker regions of the result (weighted by 1 - luma); negative increases contrast. Default 0, range -8..2. |
| `hue_shift` | Hue Shift | float | 0 | -8..8 | Tone | Shifts the hue in revolutions (red to green to blue to red = 1), rotating RGB around the neutral axis. Default 0. |
| `saturation` | Saturation | float | 1 | -2..8 | Tone | Scales colour saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, range -2..8. |
| `filter` | Filter | bool | off | — | Filter | Turns on a smoothing convolution filter for the texture. Clean-room approximation: analytic low-pass contrast compression (no per-pixel resampling loop). Default off. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

6 presets: `classic_flux`, `teal_liquid_metal`, `magma_cells`, `ink_in_water`, `neon_sea`, `overlay_flux_opaque`.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_flux` | Documented Sapphire defaults: 4-cycle 2-octave liquid flux, bubble amount 1, smooth 0.25, morph [0, 1] at 0.3/s, teal-black Color0 over white Color1, Texture Only. | all documented defaults |
| `teal_liquid_metal` | Deep teal-to-ice liquid metal with four octaves, slightly softer bubbles, rotated warp and all mid stops enabled. | `{"frequency":3,"octaves":4,"bubble_amount":0.8,"bubble_smooth":0.35,"rotate_warp_dir":35,"morph_speed":0.45,"color0":[0,0.04,0.08],"color1":[0.75,1,1],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.55,0.8,0.86],"mid_color2":[0.25,0.55,0.65],"mid_color3":[0.06,0.25,0.34],"brightness1":1.1,"saturation":1.3}` |
| `magma_cells` | Negative bubble amount gives bright molten blobs with dark edges, coloured with a black-to-gold ramp. | `{"frequency":3.5,"octaves":3,"bubble_amount":-1,"bubble_smooth":0.22,"morph_speed":0.22,"color0":[0.06,0,0],"color1":[1,0.85,0.4],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.95,0.55,0.15],"mid_color2":[0.65,0.16,0.04],"mid_color3":[0.3,0.03,0],"saturation":1.4,"scale_lights":1.1}` |
| `ink_in_water` | Slower five-octave monochrome smoke with stronger smoothing, diagonal morph drift and the analytic Filter enabled. | `{"frequency":2.2,"octaves":5,"bubble_amount":0.55,"bubble_smooth":0.6,"morph_speed":0.55,"morph":[1,0.4],"color0":[0.01,0.01,0.02],"color1":[0.85,0.9,1],"filter":true,"seed":0.62}` |
| `neon_sea` | Magenta-cyan neon sea with negative bubble amount, rotated warp direction and boosted saturation. | `{"frequency":4.5,"octaves":3,"bubble_amount":-0.85,"bubble_smooth":0.18,"rotate_warp_dir":120,"morph_speed":0.4,"color0":[0.08,0,0.12],"color1":[1,0.35,0.8],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.9,0.45,0.95],"mid_color2":[0.5,0.15,0.65],"mid_color3":[0.2,0.04,0.35],"brightness1":1.2,"saturation":1.5}` |
| `overlay_flux_opaque` | Warm liquid flux overlaid on the source/background as an opaque result. | `{"combine":"Overlay","bg_brightness":0.9,"output_opacity":"All Opaque","bubble_amount":-0.6,"bubble_smooth":0.3,"color0":[0,0,0],"color1":[1,0.92,0.8],"brightness1":1.05,"saturation":1.15}` |

## Cost, fuel and approximations

- The vendor's unpublished bubble warp, liquid shaping and convolution Filter kernels are approximated: the warp is a two-sample rotated 3D-noise displacement, bubble shaping is the closed-form sin profile described above, and Filter is an analytic low-pass contrast compression rather than a sampled convolution.
- **Cost / fuel:** 3 mask passes plus the final shader (4 units). Per pixel the shader performs `Octaves + 2` 3D value-noise calls (default 4, maximum 12) plus closed-form trig/ramp/grade arithmetic; the optional Filter adds only a few arithmetic ops. The 1.8.0 budget (200M + 1024 fuel/pixel, cap 2B) makes defaults light and maximum-octave large frames the only heavy case.
- Ranges documented as any / 0 or greater are capped (Frequency 0.01..100, Frequency Rel X 0.01..100, Seed 0..10000, Bubble Amount +-8, Bubble Smooth 0.008..8, Rotate Warp Dir +-1440, Morph Speed +-32, Morph components +-16, Shift +-100, Brightness1/PreScale/ScaleLights/BgBrightness 0..8, Offset0/OffsetDarks as listed, Hue Shift +-8, Saturation -2..8) for numeric stability; internal clamps mirror them.
- No on-screen widgets exist; all documented effect controls plus the shared NinoCut `use_mask` toggle, Input/Output Opacity, Combine and Mask controls are exposed. `Frequency` is additionally bounded by frame size and Octaves so the finest octave keeps ~2 px wavelength.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and `--out ... --no-package`) for this suite; CLI renders are intentionally not run in this repo. Fuel figures above are analytic bounds, not measured timings.
