# TextureLoops

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_textureloops` (catalog `fx-sapphire-textureloops`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureLoops). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Builds an abstract loop texture. A ramped base noise pattern is overlaid with three independently coloured sets of concentric ring loops driven by noise-field contours; each set has its own relative frequency, thickness delta, brightness and colour, and the three sets are combined with Add, Screen, Diff or Comp. Phase Start/Phase Speed pulse the rings over time, Softness/Smooth shape and defocus the edges, Invert flips the combined result, and the shared grade, Background/Combine, Opacity and Mask pipeline finish the image. Same-size premultiplied RGBA8 output.

## Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension and shifted by `Shift` (frame units). `Frequency` (clamped to frame size) and `Frequency Rel X` scale the noise-pattern coordinates `qx`, `qy`.
- **Base ramp scalar**: two 2D value-noise samples (`0.65*b0 + 0.35*b1`) at the shifted coordinates are contrast-expanded to a scalar in 0..1. After Pre Scale Lights / Pre Offset Darks, the scalar indexes the five-stop ramp Color0 -> optional Mid Color3 (0.25) -> optional Mid Color2 (0.5) -> optional Mid Color1 (0.75) -> Color1*Brightness1, with Offset0 added to Color0.
- **Loop sets 1-3 (unrolled, no loop)**: each set uses one deterministic 2D value noise field (`n1`, `n2`, `n3`) with its own seed/offset. Ring phase is `phase = n_j * Loop Freq * LoopsJ Freq + PhaseStart + PhaseSpeed*time + phaseOffset_j` (offsets 0, 0.17, 0.33); `ring_j = 0.5 + 0.5*cos(2*pi*phase)`. Loop thickness `half_j = clamp(0.06 + 0.22*(Thickness + LoopsJ Thick), 0.01, 0.75)`; profile `p_j = smoothstep(1 - half_j - seff, 1 - half_j + seff, ring_j) * gain`.
- **Softness / Smooth**: `seff = clamp(Softness * (0.35 + 0.25*Smooth), 0.005, 2.0)` and `gain = 1/(1 + 0.18*Smooth)`; Smooth analytically widens edges and lowers peak gain (defocus approximation) with no neighbourhood sampling.
- **Layer colours and Combine Loops**: `layer_j = p_j * LoopsJ Bright * LoopsJ Color` (straight RGB). Combine Loops operates on the three layers: Add sums them; Screen computes `1 - prod(1 - clamp(layer_j, 0, 1))`; Diff computes `abs(abs(l1 - l2) - l3)`; Comp composites loop 2 over loop 3 and loop 1 over that using `p_j` as coverage. The combined loop RGB is added (clamped) to the ramped base colour; Invert replaces it with `1 - colour`.
- **Grade**: Scale Lights multiplies RGB; Offset Darks adds `OffsetDarks * (1 - luma)`; Hue Shift rotates RGB around the neutral axis by `HueShift * 360 deg`; Saturation scales chroma around Rec.709 luma (-2..8).
- **Combine / opacity / mask**: Background (optional `background` input, else source) scaled by Bg Brightness; Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity and Output Opacity as documented; optional mask (Luma/Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends with the Source clip. RGBA8 output is premultiplied.

## Controls

48 typed parameters across groups `Pattern`, `Loops`, `Transform`, `Pre Tone`, `Colour Ramp`, `Tone`, `Loops1`, `Loops2`, `Loops3`, `Composite`, `Alpha`, `Mask`; optional inputs `background` (role background) and `mask` (role matte); output `rgba8` same dimensions, premultiplied. Parameter values outside the listed bounds are clamped internally.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `frequency` | Frequency | float | 3 | 0.01..100 | Pattern | Spatial frequency of the underlying noise patterns; increase to zoom out, decrease to zoom in. Default 3, range 0.01..100; internally clamped to keep the noise pattern >= ~2 px. |
| `frequency_rel_x` | Frequency Rel X | float | 1 | 0.01..100 | Pattern | Relative horizontal frequency of the noise patterns; increase to stretch vertically, decrease to stretch horizontally. Default 1, range 0.01 or greater. |
| `loop_freq` | Loop Freq | float | 4 | 1..100 | Loops | Frequency of the loops within the noise patterns; increase for more concentric loops, decrease for fewer. Default 4, range 1 or greater (clean-room cap 100). |
| `phase_start` | Phase Start | float | 0 | -1000..1000 | Loops | Phase of the ring loops in cycles; shifts loops inwards or outwards. Default 0; clean-room bounded +-1000. |
| `phase_speed` | Phase Speed | float | 0.1 | -64..64 | Loops | Automatic change in phase per second; non-zero values make the loops pulse inwards/outwards over time. Default 0.1; clean-room bounded +-64. |
| `seed` | Seed | float | 1 | 0..10000 | Pattern | Deterministic noise seed; different values give different loop fields, the same value repeats identically. Default 1. |
| `thickness` | Thickness | float | 0.1 | -1..2 | Loops | Controls the thickness of the loops (negative values thin them, larger values broaden the ring bands). Default 0.1, range -1..2. |
| `softness` | Softness | float | 0.2 | 0.01..4 | Loops | Softness of the loop-shape edges; increase for smoother edges or to reduce aliasing. Default 0.2, range 0.01 or greater (clean-room cap 4). |
| `smooth` | Smooth | float | 0 | 0..8 | Loops | Amount to blur/defocus the loop shapes before combining. Clean-room analytic defocus: widens edge softness and reduces peak gain (no neighbourhood sampling). Default 0, range 0 or greater (cap 8). |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension); no unit seams occur. Default [0, 0]; clean-room bounded +-100. |
| `pre_scale_lights` | Pre Scale Lights | float | 1 | 0..8 | Pre Tone | Scales the base noise pattern before applying the colour parameters and loop overlay. Default 1. |
| `pre_offset_darks` | Pre Offset Darks | float | 0 | -8..8 | Pre Tone | Offsets the darker regions of the base pattern before applying the colour parameters, weighted by (1 - scalar). Default 0; clean-room bounded +-8. |
| `brightness1` | Brightness1 | float | 1 | 0..8 | Colour Ramp | Scales the brightness of Color1 in the base colour ramp; increase for more contrast. Default 1. |
| `color1` | Color1 | color | [1, 1, 1] | — | Colour Ramp | Colour of the brighter parts of the base ramp (scalar 1). Default rgb [1, 1, 1]. |
| `mid_color1_enable` | Mid Color1 Enable | bool | off | — | Colour Ramp | Enables Mid Color1, the darker mid stop at scalar 0.75. Default off. |
| `mid_color1` | Mid Color1 | color | [0.7, 0.7, 0.7] | — | Colour Ramp | Darker mid colour between Color0 and Color1 (position 0.75). Default rgb [0.7, 0.7, 0.7]. |
| `mid_color2_enable` | Mid Color2 Enable | bool | off | — | Colour Ramp | Enables Mid Color2 at scalar 0.5. Default off. |
| `mid_color2` | Mid Color2 | color | [0.5, 0.5, 0.5] | — | Colour Ramp | Mid colour between Color0 and Color1 (position 0.5). Default rgb [0.5, 0.5, 0.5]. |
| `mid_color3_enable` | Mid Color3 Enable | bool | off | — | Colour Ramp | Enables Mid Color3, the lighter mid stop at scalar 0.25. Default off. |
| `mid_color3` | Mid Color3 | color | [0.2, 0.2, 0.2] | — | Colour Ramp | Lighter mid colour between Color0 and Color1 (position 0.25). Default rgb [0.2, 0.2, 0.2]. |
| `color0` | Color0 | color | [0, 0, 0] | — | Colour Ramp | Colour of the darker parts of the base ramp (scalar 0). Default rgb [0, 0, 0]. |
| `offset0` | Offset0 | float | 0 | -8..8 | Colour Ramp | Adds this value to Color0; decrease to a negative value for more contrast. Default 0; clean-room bounded +-8. |
| `scale_lights` | Scale Lights | float | 1 | 0..8 | Tone | Scales the RGB result after the ramp and loop overlay are combined. Default 1. |
| `offset_darks` | Offset Darks | float | 0 | -8..8 | Tone | Adds this gray value to the darker regions of the result (weighted by 1 - luma); negative increases contrast. Default 0; clean-room bounded +-8. |
| `hue_shift` | Hue Shift | float | 0 | -8..8 | Tone | Shifts the hue in revolutions (red to green to blue to red = 1), rotating RGB around the neutral axis. Default 0. |
| `saturation` | Saturation | float | 1 | -2..8 | Tone | Scales colour saturation around Rec.709 luma; 0 is monochrome, negative values invert chroma. Default 1; clean-room bounded -2..8. |
| `loops1_freq` | Loops1 Freq | float | 1 | 0.01..100 | Loops1 | Relative frequency of the first set of loops; multiplies the shared Loop Freq. Default 1, range 0.01 or greater (clean-room cap 100). |
| `loops1_thick` | Loops1 Thick | float | 0 | -1..1 | Loops1 | Adds this amount to the shared Thickness for the first set of loops. Default 0, range -1..1. |
| `loops1_bright` | Loops1 Bright | float | 1 | 0..8 | Loops1 | Scales the brightness of the first set of loops; 0 removes that set. Default 1, range 0 or greater (cap 8). |
| `loops1_color` | Loops1 Color | color | [1, 1, 1] | — | Loops1 | Colour of the first set of loops. Default rgb [1, 1, 1]. |
| `loops2_freq` | Loops2 Freq | float | 1 | 0.01..100 | Loops2 | Relative frequency of the second set of loops; multiplies the shared Loop Freq. Default 1, range 0.01 or greater (clean-room cap 100). |
| `loops2_thick` | Loops2 Thick | float | 0 | -1..1 | Loops2 | Adds this amount to the shared Thickness for the second set of loops. Default 0, range -1..1. |
| `loops2_bright` | Loops2 Bright | float | 1 | 0..8 | Loops2 | Scales the brightness of the second set of loops; 0 removes that set. Default 1, range 0 or greater (cap 8). |
| `loops2_color` | Loops2 Color | color | [1, 1, 1] | — | Loops2 | Colour of the second set of loops. Default rgb [1, 1, 1]. |
| `loops3_freq` | Loops3 Freq | float | 1 | 0.01..100 | Loops3 | Relative frequency of the third set of loops; multiplies the shared Loop Freq. Default 1, range 0.01 or greater (clean-room cap 100). |
| `loops3_thick` | Loops3 Thick | float | 0 | -1..1 | Loops3 | Adds this amount to the shared Thickness for the third set of loops. Default 0, range -1..1. |
| `loops3_bright` | Loops3 Bright | float | 1 | 0..8 | Loops3 | Scales the brightness of the third set of loops; 0 removes that set. Default 1, range 0 or greater (cap 8). |
| `loops3_color` | Loops3 Color | color | [1, 1, 1] | — | Loops3 | Colour of the third set of loops. Default rgb [1, 1, 1]. |
| `invert` | Invert | bool | off | — | Tone | If enabled, the combined texture colours (ramp background plus loop overlay) are inverted before grading. Default off. |
| `combine_loops` | Combine Loops | enum | Diff | Add / Screen / Diff / Comp | Loops | Operation used to combine the three coloured loop sets: Add sums them; Screen screens them; Diff takes successive absolute differences; Comp composites loop 2 over loop 3 and loop 1 over that. Default Diff. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

7 presets: `classic_loops`, `neon_triple_rings`, `emerald_mandala`, `crimson_lace`, `soft_focus_pastel`, `retro_diffraction`, `overlay_loops_opaque`.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_loops` | Documented Sapphire defaults: 3-cycle noise, Loop Freq 4, phase speed 0.1, thickness 0.1, softness 0.2, monochrome Color0 black to Color1 white with white loop sets combined by Diff, Texture Only. | all documented defaults |
| `neon_triple_rings` | Magenta, cyan and gold concentric loops added over a dark purple base with a denser Loop Freq and faster phase. | `{"color0":[0.02,0,0.05],"color1":[0.15,0.04,0.25],"loops1_color":[1,0.3,0.75],"loops2_color":[0.25,0.85,1],"loops3_color":[1,0.9,0.35],"loops1_bright":1.4,"loops2_bright":1.2,"loops3_bright":1.1,"combine_loops":"Add","loop_freq":3.2,"thickness":0.12,"softness":0.15,"phase_speed":0.25,"saturation":1.3,"scale_lights":1.15,"seed":1.7}` |
| `emerald_mandala` | Layered green and gold mandala rings with three different relative frequencies, screened together over a deep green ramp. | `{"loops1_freq":1,"loops2_freq":1.4,"loops3_freq":0.75,"loops1_thick":0.08,"loops2_thick":-0.02,"loops3_thick":0.04,"loops1_color":[0.55,1,0.8],"loops2_color":[1,0.9,0.45],"loops3_color":[0.3,0.9,0.65],"combine_loops":"Screen","color0":[0,0.03,0.02],"color1":[0.1,0.35,0.25],"smooth":0.25,"loop_freq":5.5,"frequency":2.2,"phase_speed":0.05}` |
| `crimson_lace` | Fine red lace composited from three sets (loops1 over loops2 over loops3) on a dark crimson gradient. | `{"color0":[0.04,0,0],"color1":[0.45,0.05,0.07],"loops1_color":[1,0.65,0.55],"loops2_color":[1,0.25,0.2],"loops3_color":[1,0.85,0.7],"thickness":0.06,"softness":0.3,"smooth":0.15,"combine_loops":"Comp","loops1_bright":1.2,"loops2_bright":1.4,"loops3_bright":0.9,"scale_lights":1.1,"saturation":1.2}` |
| `soft_focus_pastel` | Dreamy pastel loops with analytic Smooth 1.2, wide soft edges, thicker rings, screened over a lavender ramp with all mid stops. | `{"frequency":2,"loop_freq":3,"smooth":1.2,"softness":0.45,"thickness":0.18,"loops1_color":[1,0.7,0.85],"loops2_color":[0.65,0.85,1],"loops3_color":[1,0.95,0.7],"combine_loops":"Screen","color0":[0.03,0.02,0.05],"color1":[0.95,0.9,0.98],"mid_color1_enable":true,"mid_color2_enable":true,"mid_color3_enable":true,"mid_color1":[0.82,0.74,0.9],"mid_color2":[0.52,0.42,0.68],"mid_color3":[0.22,0.16,0.36],"phase_speed":0.03}` |
| `retro_diffraction` | Thin crisp Diff-combined rings with slightly offset relative frequencies and cyan/magenta/yellow tints. | `{"loop_freq":6,"thickness":0.04,"softness":0.08,"smooth":0,"phase_speed":0.3,"color0":[0,0,0],"color1":[0.9,0.95,1],"loops1_color":[0.4,1,0.9],"loops2_color":[1,0.5,0.9],"loops3_color":[1,0.95,0.5],"combine_loops":"Diff","loops2_freq":1.15,"loops3_freq":0.85,"loops1_bright":1.3,"loops2_bright":1.25,"loops3_bright":1.2,"saturation":1.25}` |
| `overlay_loops_opaque` | Warm white loops screened over the source/background and combined with Overlay as an opaque result. | `{"combine":"Overlay","bg_brightness":0.8,"output_opacity":"All Opaque","color0":[0,0,0],"color1":[1,0.9,0.75],"loops1_color":[1,0.95,0.88],"loops2_color":[1,0.9,0.8],"loops3_color":[1,0.98,0.92],"combine_loops":"Screen","brightness1":1.1,"loop_freq":4.5,"softness":0.25}` |

## Cost, fuel and approximations

- The vendor's exact loop-shape generation and set-combination equations are unpublished. The clean-room model drives each loop set as sine-ring contours of a bounded value-noise field and combines layer colours via the documented Add/Screen/Diff/Comp operations; the ramped noise base plus additive loop overlay is a documented clean-room interpretation of the shared colour and per-set loop controls.
- **Cost / fuel:** 3 mask passes plus the final shader (4 units). Per pixel exactly 5 2D value-noise calls (2 base + 3 unrolled loop sets) plus closed-form cos/smoothstep/ramp/grade arithmetic; cost does not depend on Loop Freq, Thickness or which Combine Loops mode is active.
- Smooth is an analytic edge widening + gain reduction (no spatial blur samples), approximating the documented defocus behaviour without neighbourhood resampling.
- Ranges documented as any / 0 or greater are capped (Frequency 0.01..100, Frequency Rel X 0.01..100, Loop Freq 1..100, Phase Start +-1000, Phase Speed +-64, Seed 0..10000, Softness 0.01..4, Smooth 0..8, Shift +-100, LoopsJ Freq 0.01..100, Brightness1/PreScale/ScaleLights/LoopsJ Bright/BgBrightness 0..8, Offset0/OffsetDarks as listed, Hue Shift +-8, Saturation -2..8) for numeric stability; internal clamps mirror them.
- No on-screen widgets exist; all documented effect controls plus the shared NinoCut `use_mask` toggle, Input/Output Opacity, Combine and Mask controls are exposed. `Frequency` is additionally bounded by frame size so the noise pattern stays >= ~2 px.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and `--out ... --no-package`) for this suite; CLI renders are intentionally not run in this repo. Fuel figures above are analytic bounds, not measured timings.
