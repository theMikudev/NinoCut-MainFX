# TextureWeave

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_textureweave` (catalog `fx-sapphire-textureweave`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureWeave, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Makes an abstract woven texture of rounded strands crossing at right angles. Horizontal strands repeat at Frequency with sinusoidal cross-sections and are wiggled along their length by an fBm noise (H Freq Rel X, H Octaves, crawling with H Speed X); vertical strands use V Frequency, V Freq Rel Y, V Octaves and V Speed Y. Alternating over/under strand cells create the plain weave; an analytic S-curve sharpening pass (Sharpen, Sharpen Width) tightens edges, then Pre Scale/Offset, a five-stop ramp (Color0 -> optional Mid Color3/2/1 -> Color1), grade, combine and mask produce same-size premultiplied RGBA8 output.

### Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension; Shift + Shift Speed * time translates the texture. Base strand frequency is `min(Frequency, 0.35 * minDim)` so strands stay >= ~3 px.
- **Horizontal strands**: strand coordinate `phaseH = v * fe + 0.45 * (hWave - 0.5)`; hWave is an fBm of `noise2` varying mainly along x with base frequency `min(fe * H Freq Rel X * 0.5, 0.5 * minDim / 2^(H Octaves - 1))`, octave amplitude 0.5^i, crawling via `-time * H Speed X * 0.25` on the x noise coordinate. Profile `sin(pi * fract(phaseH))` is a rounded strand ridge.
- **Vertical strands**: `phaseV = u * fe * V Frequency + 0.45 * (vWave - 0.5)` with vWave built from `V Freq Rel Y`, `V Octaves`, `V Speed Y` and the same frequency cap.
- **Plain weave**: strand indices `floor(phaseH)`, `floor(phaseV)`; when `mod(i + j, 2) < 0.5` the horizontal strand is on top, otherwise the vertical one. Top profile is `max(topProfile, 0.18 * lowerProfile)` so the lower strand peeks at crossings.
- **Sharpen**: analytic cubic S-curve accent on the weave scalar: `t' = clamp(t + Sharpen * clamp(Sharpen Width * 2.5, 0, 1) * 1.5 * t(1-t)(2t-1), 0, 1)`; positive values tighten strand edges, negative values soften them. It is not a spatial convolution.
- **Tone / colour**: Pre Scale Lights, Pre Offset Darks -> five-stop piecewise-linear ramp Color0 (0) -> Mid Color3 (0.25, optional) -> Mid Color2 (0.5, optional) -> Mid Color1 (0.75, optional) -> Color1 (1, scaled by Brightness1; Offset0 added to Color0) -> Scale Lights -> Offset Darks -> Hue Shift (turns, rotation around neutral axis) -> Saturation around Rec.709 luma.
- **Combine / opacity / mask**: Background (optional `background` input, else source) * Bg Brightness combined via Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity (All Opaque/Normal/As Premult), Output Opacity (All Opaque/Copy From Input), optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask).

## Controls

37 parameters (all animatable except enum/bool toggles and Show Frequency), optional inputs `background` (role background) and `mask` (role matte), output `rgba8` same dimensions. Parameter values outside the listed bounds are clamped internally as documented.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 20 | 0.01..100 | Weave | Spatial frequency of the texture (strand rows per smaller frame dimension); increase to zoom out, decrease to zoom in. Default 20. Internally clamped to keep strands >= ~3 px. |
| `h_freq_rel_x` | H Freq Rel X | float | 0.2 | 0.01..100 | Horizontal Strands | Relative horizontal frequency of the horizontal strands; increase to make shorter, decrease to make longer. Default 0.2. |
| `h_octaves` | H Octaves | int | 2 | 1..10 | Horizontal Strands | Number of noise octaves used for the horizontal strand wiggle. Default 2, range 1..10. |
| `h_speed_x` | H Speed X | float | 0 | -64..64 | Horizontal Strands | Horizontal crawl speed of the horizontal strands along their lengths; 0 keeps them static. Default 0. |
| `v_frequency` | V Frequency | float | 1 | 0.01..100 | Vertical Strands | Relative frequency of the vertical strands; increase to make smaller, decrease to make larger. Default 1. |
| `v_freq_rel_y` | V Freq Rel Y | float | 0.2 | 0.01..100 | Vertical Strands | Relative vertical frequency of the vertical strands; increase to make shorter, decrease to make longer. Default 0.2. |
| `v_octaves` | V Octaves | int | 2 | 1..10 | Vertical Strands | Number of noise octaves used for the vertical strand wiggle. Default 2, range 1..10. |
| `v_speed_y` | V Speed Y | float | 0 | -64..64 | Vertical Strands | Vertical crawl speed of the vertical strands along their lengths; 0 keeps them static. Default 0. |
| `seed` | Seed | float | 0.123 | 0..10000 | Pattern | Deterministic noise seed; different values give different weaves, the same value repeats identically. Default 0.123. |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| `shift_speed` | Shift Speed | vec2 | [0, 0] | — | Transform | Automatic translation speed in frame units per second (Shift + Shift Speed * time). Default [0, 0]. |
| `sharpen` | Sharpen | float | 1 | -8..8 | Sharpen | Amount of post-process sharpening; positive values tighten edges (cubic S-curve accent), negative values soften them. Default 1. |
| `sharpen_width` | Sharpen Width | float | 0.1 | 0..2 | Sharpen | Width of the sharpening effect relative to the texture; higher values affect wider areas near edges, lower values only sharp edges. Default 0.1. |
| `pre_scale_lights` | Pre Scale Lights | float | 1 | 0..8 | Pre Tone | Scales the procedural scalar before the colour ramp. Default 1. |
| `pre_offset_darks` | Pre Offset Darks | float | 0 | -8..8 | Pre Tone | Offsets the darker regions of the procedural scalar (added as value * (1 - scalar)) before the colour ramp. Default 0. |
| `brightness1` | Brightness1 | float | 1 | 0..8 | Colour Ramp | Scales the brightness of Color1; increase for more contrast. Default 1. |
| `color1` | Color1 | color | [1, 1, 1] | — | Colour Ramp | Colour of the brighter parts of the texture (top stop of the ramp). Documented default rgb [1, 1, 1]. |
| `mid_color1_enable` | Mid Color1 Enable | bool | off | — | Colour Ramp | Enables Mid Color1, the darker mid stop placed at texture position 0.75. Default off. |
| `mid_color1` | Mid Color1 | color | [0.7, 0.7, 0.7] | — | Colour Ramp | Darker mid colour between Color1 and Color0 (position 0.75). Documented default rgb [0.7, 0.7, 0.7]. |
| `mid_color2_enable` | Mid Color2 Enable | bool | off | — | Colour Ramp | Enables Mid Color2, the middle stop placed at texture position 0.5. Default off. |
| `mid_color2` | Mid Color2 | color | [0.5, 0.5, 0.5] | — | Colour Ramp | Mid colour between Color1 and Color0 (position 0.5). Documented default rgb [0.5, 0.5, 0.5]. |
| `mid_color3_enable` | Mid Color3 Enable | bool | off | — | Colour Ramp | Enables Mid Color3, the lighter mid stop placed at texture position 0.25. Default off. |
| `mid_color3` | Mid Color3 | color | [0.2, 0.2, 0.2] | — | Colour Ramp | Lighter mid colour between Color1 and Color0 (position 0.25). Documented default rgb [0.2, 0.2, 0.2]. |
| `color0` | Color0 | color | [0, 0, 0] | — | Colour Ramp | Colour of the darker parts of the texture (bottom stop of the ramp). Documented default rgb [0, 0, 0]. |
| `offset0` | Offset0 | float | 0 | -4..4 | Colour Ramp | Adds this value to Color0 (all channels); decrease to a negative value for more contrast. Default 0. |
| `scale_lights` | Scale Lights | float | 1 | 0..8 | Tone | Scales the RGB result after the colour ramp. Default 1. |
| `offset_darks` | Offset Darks | float | 0 | -8..2 | Tone | Adds this gray value to the darker regions of the result (weighted by 1 - luma); negative increases contrast. Default 0. |
| `hue_shift` | Hue Shift | float | 0 | -8..8 | Tone | Shifts the hue in revolutions (red to green to blue to red = 1), rotating RGB around the neutral axis. Default 0. |
| `saturation` | Saturation | float | 1 | -2..8 | Tone | Scales colour saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1, documented range -2..8. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

7 presets: classic_weave (documented defaults), crawling_burlap, silk_teal, golden_tweed, screen_wire_mesh, drift_linen, masked_rose_weave (needs mask input).

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_weave` | Documented Sapphire defaults: white 20-strand plain weave with crisp 2-octave wiggles and Sharpen 1 on black. | all documented defaults |
| `crawling_burlap` | Warm five-stop burlap with four wiggle octaves and both strand sets crawling over time. | `frequency` = 24, `h_freq_rel_x` = 0.35, `h_octaves` = 4, `h_speed_x` = 1.5, `v_octaves` = 4, `v_speed_y` = 1.5, `sharpen` = 1.4, `color0` = [0.12,0.08,0.04], `mid_color3_enable` = true, `mid_color2_enable` = true, `mid_color1_enable` = true, `mid_color3` = [0.32,0.22,0.12], `mid_color2` = [0.52,0.4,0.25], `mid_color1` = [0.7,0.58,0.38], `color1` = [0.86,0.72,0.5] |
| `silk_teal` | Fine, softer teal silk with lower frequency, longer strand variation and gentler sharpening. | `frequency` = 12, `h_freq_rel_x` = 0.12, `v_frequency` = 1.2, `v_freq_rel_y` = 0.15, `h_octaves` = 3, `v_octaves` = 3, `sharpen` = 0.7, `sharpen_width` = 0.2, `color0` = [0,0.06,0.08], `color1` = [0.7,1,0.95], `scale_lights` = 1.1, `saturation` = 1.2 |
| `golden_tweed` | Dense golden tweed with higher strand counts, stronger sharpening and all mid stops enabled. | `frequency` = 30, `h_freq_rel_x` = 0.5, `v_frequency` = 1.5, `v_freq_rel_y` = 0.3, `h_octaves` = 3, `v_octaves` = 3, `sharpen` = 1.8, `sharpen_width` = 0.15, `color0` = [0.1,0.05,0], `mid_color3_enable` = true, `mid_color2_enable` = true, `mid_color1_enable` = true, `mid_color3` = [0.4,0.22,0.06], `mid_color2` = [0.72,0.45,0.15], `mid_color1` = [0.9,0.62,0.25], `color1` = [1,0.78,0.35] |
| `screen_wire_mesh` | Cool white wire mesh screened over the source/background as an opaque overlay. | `combine` = "Screen", `color0` = [0,0,0], `color1` = [0.85,0.9,1], `frequency` = 18, `sharpen` = 1.2, `output_opacity` = "All Opaque", `bg_brightness` = 0.7 |
| `drift_linen` | Natural linen drifting diagonally while both strand sets crawl slowly. | `frequency` = 16, `h_freq_rel_x` = 0.18, `v_frequency` = 1.1, `v_freq_rel_y` = 0.2, `shift_speed` = [0.08,0.04], `h_speed_x` = 0.6, `v_speed_y` = 0.6, `color0` = [0.08,0.07,0.06], `color1` = [0.92,0.9,0.84], `sharpen` = 0.9 |
| `masked_rose_weave` | Rose-pink weave applied only inside mask input regions (needs mask input and use_mask). | `use_mask` = true, `frequency` = 22, `sharpen` = 1.5, `color0` = [0.03,0.03,0.05], `color1` = [1,0.6,0.75], `h_speed_x` = 0.8, `v_speed_y` = 0.8 |

## Cost, fuel and approximations

- **Cost / fuel:** 3 mask passes plus the final shader (4 units). The shader performs `H Octaves + V Octaves` 2D value-noise calls per pixel (default 4; maximum 20) plus closed-form profile, ramp and grade arithmetic, with no source resampling. Fuel stays modest for defaults; very large frames with high H/V Octaves can approach the NinoCut 1.8.0 budget (200M + 1024 fuel/pixel, cap 2B).
- **Approximations and clean-room caps:**
  - The original strand generator and post sharpening filter are unpublished. Clean-room definition: two noise-modulated rounded sinusoidal strand sets, alternating checker over/under, and an analytic S-curve sharpening accent.
  - Sharpen Width maps to a saturating gain (`clamp(Sharpen Width * 2.5, 0, 1)`) rather than a spatial filter radius, so wider settings scale the accent strength of the S-curve instead of blurring neighbours.
  - Ranges documented as 'any' are capped (H/V Speed +-64, Sharpen -8..8, Sharpen Width 0..2, Shift +-100, Shift Speed +-100); internal clamps mirror them.
  - All documented effect controls plus shared Combine / Input Opacity / Output Opacity / Mask controls are exposed.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` / `Noise Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and build) in this repository. CLI renders are validated separately by the suite harness; fuel figures above are analytic cost bounds, not measured timings.
