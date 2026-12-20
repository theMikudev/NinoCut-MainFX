# TextureChromaSpiral

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_texturechromaspiral` (catalog `fx-sapphire-texturechromaspiral`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TextureChromaSpiral). Built only from the public Boris FX documentation summary, documented inputs and documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Creates an abstract chroma-spiral texture from a bounded fBm value-noise field sampled through a radial log-spiral warp. The three colour channels sample slightly rotated and scaled spiral coordinates, producing rainbow prism fringes whose width is controlled analytically by Steps. Brightness, Color and a gray Offset grade the result, then the straight texture combines with the Background (optional background input or source) using six Combine modes, Input/Output Opacity and optional mask blending. Output is same-size premultiplied RGBA8.

## Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension (`u`, `v`). The warp center is `Center` (frame units), giving `dx = u - cx`, `dy = v - cy`, radius `r = sqrt(dx^2 + dy^2)` and angle `a = atan2(dy, dx)`.
- **Spiral warp**: `Z Dist` (`z`, 0.001..100) sets the log-spiral depth, `Rotate` (`deg`, +-1440) sets the angular twist. `zlog = log(1 + r / z)`, `spin = a + radians(Rotate) * zlog`, `rzoom = r * (1 + 0.35 * zlog)`. Rotate 0 gives a straight radial zoom (`spin = a`); non-zero Rotate twists log-radius into a spiral.
- **Steps (analytic spectral dispersion)**: `Steps` is clamped 3..100; `disp = 2.6 / Steps`. R/G/B channels sample the spiral at angles `spin - disp`, `spin`, `spin + disp` and radii `rzoom * (1 - 0.45*disp)`, `rzoom`, `rzoom * (1 + 0.45*disp)`. Larger Steps shrink the channel offsets (smoother, tighter colour) while smaller Steps spread them into strong prism arcs. No per-pixel sampling loop is used.
- **Noise fBm**: `Noise Octaves` (1..10) layers of deterministic 2D value noise (`noise2`, halving amplitude, doubled frequency) are evaluated per channel at `(cos(angle)*radius*freq + Noise Shift*freq, sin(angle)*radius*freq + Noise Shift*freq)` with seed offsets; base frequency is clamped so the finest octave keeps >= ~2 px wavelength. Each channel sum is normalised and contrast-expanded by `(n - 0.5) * 2.2 + 0.5`.
- **Colour**: `RGB = clamp(channelNoise * Brightness * Color + Offset, 0, 1)` with Offset a gray addition (0.5 middle gray, 1 white).
- **Combine / opacity / mask**: Background (optional `background` input, else the source) is scaled by Bg Brightness and combined with Texture Only / Mult / Add / Screen / Difference / Overlay; Input Opacity (All Opaque / Normal / As Premult) and Output Opacity (All Opaque / Copy From Input) are applied as documented. Optional mask (Luma or Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends the result with the Source clip. RGBA8 output is premultiplied.

## Controls

19 typed parameters across groups `Pattern`, `Transform`, `Spiral`, `Colour`, `Composite`, `Alpha`, `Mask`; optional inputs `background` (role background) and `mask` (role matte); output `rgba8` same dimensions, premultiplied. Parameter values outside the listed bounds are clamped internally.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `noise_frequency` | Noise Frequency | float | 6 | 0.01..100 | Pattern | Spatial frequency of the initial noise texture; increase to zoom out, decrease to zoom in. Default 6; internally clamped so the finest octave wavelength stays above ~2 px. |
| `noise_octaves` | Noise Octaves | int | 3 | 1..10 | Pattern | Number of summed noise layers; each octave doubles frequency and halves amplitude. Default 3, range 1..10. |
| `noise_shift` | Noise Shift | vec2 | [0, 0] | — | Transform | Translation offset of the initial noise texture in frame units (1 = smaller frame dimension). Default [0, 0]; clean-room bounded +-100. |
| `noise_seed` | Noise Seed | float | 0.23 | 0..10000 | Pattern | Deterministic noise seed; different values give different chroma spirals, the same value repeats identically. Default 0.23. |
| `center` | Center | vec2 | [0, 0] | — | Transform | Center location of the chroma warp in screen coordinates relative to the frame center (frame units). Default [0, 0]; clean-room bounded +-10. |
| `z_dist` | Z Dist | float | 0.7 | 0.001..100 | Transform | Distance over which the chroma spiral warp is applied; larger values push the spiral axis deeper and flatten the twist, smaller values tighten it. Default 0.7, range 0.001 or greater. |
| `rotate` | Rotate | float | -8 | -1440..1440 | Transform | Rotation of the spiral in degrees; 0 gives a straight zoom rather than a spiral. Default -8. |
| `steps` | Steps | int | 12 | 3..100 | Spiral | Number of colour samples along the spectrum included analytically: larger values tighten the chromatic dispersion and smooth the colour transitions; smaller values spread the channels into stronger prism fringes. Default 12, range 3..100 (no per-pixel sampling loop). |
| `brightness` | Brightness | float | 1 | 0..8 | Colour | Scales the brightness of the result before the fixed colour scale. Default 1. |
| `color` | Color | color | [1, 1, 1] | — | Colour | Scales the colour of the result; for example [1, 1, 0] zeroes blue. Default rgb [1, 1, 1]. |
| `offset` | Offset | float | 0 | -8..8 | Colour | Adds this gray value to the result (subtracts if negative); 0 has no effect, 0.5 is middle gray and 1 is white. Default 0; clean-room bounded +-8. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

6 presets: `classic_chroma_spiral`, `rainbow_vortex`, `prism_tunnel`, `deep_blue_maelstrom`, `solar_flare_screen`, `golden_filigree_overlay`.

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_chroma_spiral` | Documented Sapphire defaults: 6-cycle 3-octave noise through a -8 degree Z 0.7 chroma spiral with 12 spectral steps, white colour and Texture Only output. | all documented defaults |
| `rainbow_vortex` | Wide chromatic vortex with stronger -42 degree twist, deeper Z Dist, 36 analytic spectral steps and a small off-centre warp center. | `{"noise_frequency":4.5,"noise_octaves":4,"rotate":-42,"z_dist":1.1,"steps":36,"center":[0.12,-0.08],"brightness":1.35}` |
| `prism_tunnel` | Tight high-frequency zoom with positive rotation, shallow Z Dist, 64 steps and warm white balance. | `{"noise_frequency":9,"noise_octaves":3,"rotate":28,"z_dist":0.35,"steps":64,"color":[1,0.9,0.78],"brightness":1.15}` |
| `deep_blue_maelstrom` | Slow broad blue-tinted spiral with five noise octaves, 70 degree rotation, deep Z Dist and 24 steps. | `{"noise_frequency":3.2,"noise_octaves":5,"rotate":70,"z_dist":2.2,"steps":24,"color":[0.55,0.72,1],"brightness":1.3,"offset":0.02,"noise_seed":0.61}` |
| `solar_flare_screen` | Warm orange-gold 18-step spiral screened over the background as an opaque overlay. | `{"noise_frequency":5.5,"noise_octaves":4,"rotate":95,"z_dist":0.5,"steps":18,"color":[1,0.82,0.55],"brightness":1.4,"offset":0.04,"noise_seed":0.41,"combine":"Screen","bg_brightness":0.85,"output_opacity":"All Opaque"}` |
| `golden_filigree_overlay` | Fine gold spiral filigree with more noise octaves and steps, overlaid on the source/background as an opaque result. | `{"noise_frequency":8,"noise_octaves":5,"rotate":-15,"z_dist":0.5,"steps":48,"color":[1,0.86,0.5],"brightness":1.15,"noise_seed":0.72,"combine":"Overlay","output_opacity":"All Opaque"}` |

## Cost, fuel and approximations

- The vendor's WarpChroma and texture-spectrum kernels are unpublished. The log-spiral warp, channel angle/radius dispersion and per-channel value-noise fBm are clean-room definitions consistent with the documented control table.
- **Cost / fuel:** 3 mask passes plus the final shader (4 units). The shader performs `3 * Noise Octaves` 2D value-noise calls per pixel (default 9, maximum 30) plus hoisted trig/log arithmetic; cost is independent of Steps because Steps is evaluated in closed form instead of a sampling loop. Default and moderate octave counts are light; maximum octaves on very large frames still benefit from the documented 2B fuel cap.
- Steps is an analytic dispersion width `2.6/Steps` rather than a literal loop of colour samples along a spectrum; larger Steps smoothly narrows the R/G/B separation.
- Ranges documented as any / 0 or greater are capped (Noise Frequency 0.01..100, Noise Seed 0..10000, Steps 3..100, Center +-10, Z Dist 0.001..100, Rotate +-1440, Brightness 0..8, Offset +-8, Bg Brightness 0..8) for numeric stability; internal clamps mirror them.
- No on-screen widgets exist; all documented effect controls plus the shared NinoCut `use_mask` toggle, Input/Output Opacity, Combine and Mask controls are exposed. `noise_frequency` is additionally bounded by frame size so the finest octave keeps ~2 px wavelength.
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and `--out ... --no-package`) for this suite; CLI renders are intentionally not run in this repo. Fuel figures above are analytic bounds, not measured timings.
