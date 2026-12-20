# TexturePlasma

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_textureplasma` (catalog `fx-sapphire-textureplasma`, vendor Boris FX Sapphire 2027, category Procedural Textures, plug-in id S_TexturePlasma, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

Generates an animated electrical-plasma texture. Sums Noise Octaves of deterministic 2D value noise (Noise Frequency, Freq Rel X, Shift, Seed), adds gradient orientation (Add Grad) and animated phase (Phase Start + Phase Speed * time), drives layered sine plasma lines (Layers, Threshold) and an analytic per-channel Gaussian glow (Glow Brightness/Color/Width with relative R/G/B widths). Straight texture colour is combined with the Background (optional background input or the source) via Texture Only/Mult/Add/Screen/Difference/Overlay and optional mask blending; output is same-size premultiplied RGBA8.

### Algorithm (clean-room)

- **Coordinates**: frame-centred, normalised by the smaller frame dimension (1 = min(width, height)). Shift is added in these frame units.
- **Noise field**: fBm of deterministic 2D value noise (`noise2`), starting at effective base frequency `min(Noise Frequency, 0.5 * minDim / 2^(Noise Octaves - 1))` (keeps the finest octave grain at roughly >= 2 px wavelength). Octave i uses frequency f * 2^i, amplitude 0.5^i, seed `Noise Seed * 53 + 3 + i * 17.31`; the normalised sum gets contrast expansion `(n - 0.5) * 1.9 + 0.5` and is clamped to 0..1.
- **Plasma lines**: `field = n * Layers + AddGrad.x * (u + shift.x) + AddGrad.y * (v + shift.y) + Phase Start + Phase Speed * time`; `raw = 0.5 + 0.5 * sin(2*pi*field)` gives undulating line peaks. Core coverage is `smoothstep(cut, cut + 0.22, raw)` with `cut = clamp(Threshold * 0.5, 0, 0.96)`, so larger Threshold yields thinner lines.
- **Line colour**: `Brightness * Color` multiplied by the line core.
- **Glow**: analytic per-channel Gaussian around the line peak, `glow = GlowBrightness * 0.30 * GlowColor_c * exp(-0.5 * (1 - raw)^2 / w_c^2)` with `w_c = 0.35 * GlowWidth * GlowWidthRel_c`. Glow is additive and independent of Color/Brightness, so a tinted halo appears around the lines. It is an analytic profile approximation of a post glow, not a blurred copy.
- **Combine / opacity / mask**: texture colour (straight, clamped) is combined with the Background (optional `background` input, else the source pixel) via Texture Only / Mult / Add / Screen / Difference / Overlay (Overlay uses the background as base). Input Opacity All Opaque/Normal/As Premult controls how stored RGB is unpremultiplied; Output Opacity All Opaque forces alpha 1, Copy From Input copies the source alpha. The optional mask (Luma of straight RGB or Alpha, 5-tap separable Gaussian Blur Mask, Invert Mask) blends the effect result with the straight Source clip.

## Controls

26 parameters (all animatable except enum/bool toggles and Show Frequency), optional inputs `background` (role background) and `mask` (role matte), output `rgba8` same dimensions. Parameter values outside the listed bounds are clamped internally as documented.

| Parameter | Label | Type | Default | Bounds / Options | Group | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `noise_frequency` | Noise Frequency | float | 1.2 | 0.01..100 | Pattern | Spatial frequency of the initial fBm noise texture; increase to zoom out, decrease to zoom in. Default 1.2. Clean-room caps at 100 and clamps internally so the finest octave keeps ~2 px wavelength. |
| `noise_freq_rel_x` | Noise Freq Rel X | float | 1 | 0.01..100 | Pattern | Relative horizontal frequency of the initial noise texture; increase to stretch vertically, decrease to stretch horizontally. Default 1. |
| `noise_octaves` | Noise Octaves | int | 4 | 1..10 | Pattern | Number of summed fBm noise layers; each octave doubles frequency and halves amplitude. Default 4, range 1..10. |
| `noise_seed` | Noise Seed | float | 0.12 | 0..10000 | Pattern | Deterministic noise seed; different values give different plasmas, the same value repeats identically. Default 0.12. |
| `add_grad` | Add Grad | vec2 | [0.1, 0] | — | Pattern | Amplitude and direction of a gradient that orients the plasma lines; increasing X makes lines more vertical, increasing Y makes them more horizontal. Default [0.1, 0]. |
| `layers` | Layers | float | 4.5 | 0..64 | Pattern | Number of layers of plasma lines; increase for a more striped effect. Default 4.5; clean-room cap 64. |
| `threshold` | Threshold | float | 0.5 | 0..8 | Pattern | Thickness of the plasma lines; increase for thinner lines, decrease for thicker and brighter ones. Default 0.5; clean-room cap 8 (values above ~1.9 approach hairline cores). |
| `shift` | Shift | vec2 | [0, 0] | — | Transform | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| `phase_start` | Phase Start | float | 0 | -1000..1000 | Animation | Phase offset of the plasma lines in line cycles. Default 0. |
| `phase_speed` | Phase Speed | float | 1 | -1000..1000 | Animation | Phase speed of the plasma lines in line cycles per second; non-zero lines undulate automatically as time advances. Default 1. |
| `brightness` | Brightness | float | 1 | 0..8 | Colour | Scales the brightness of the result (applied to Color). Default 1. |
| `color` | Color | color | [1, 1, 1] | — | Colour | Scales the colour of the plasma lines; e.g. [1, 1, 0] zeroes blue. Default rgb [1, 1, 1]. |
| `glow_brightness` | Glow Brightness | float | 3 | 0..8 | Glow | Scales the brightness of the glow applied to the plasma texture. Default 3; 0 disables the glow. |
| `glow_color` | Glow Color | color | [0.6, 0.8, 1] | — | Glow | Scales the colour of the glow applied to the plasma texture. Documented default rgb [0.6, 0.8, 1]. |
| `glow_width` | Glow Width | float | 1 | 0..8 | Glow | Width of the glow applied to the plasma texture (Gaussian falloff in line-profile distance); 0 shrinks the glow to a hairline. Default 1. |
| `glow_width_red` | Glow Width Red | float | 0.6 | 0..8 | Glow | Relative red width of the glow. Default 0.6. |
| `glow_width_grn` | Glow Width Grn | float | 1.2 | 0..8 | Glow | Relative green width of the glow. Default 1.2. |
| `glow_width_blue` | Glow Width Blue | float | 1.8 | 0..8 | Glow | Relative blue width of the glow. Default 1.8. |
| `bg_brightness` | Bg Brightness | float | 1 | 0..8 | Composite | Scales the background brightness before combining with the texture. Default 1. |
| `combine` | Combine | enum | Texture Only | Texture Only / Mult / Add / Screen / Difference / Overlay | Composite | How the texture is combined with the Background (optional background input, else the source): Texture Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Texture Only. |
| `input_opacity` | Input Opacity | enum | Normal | All Opaque / Normal / As Premult | Alpha | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| `output_opacity` | Output Opacity | enum | Copy From Input | All Opaque / Copy From Input | Alpha | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| `use_mask` | Use Mask Input (NinoCut) | bool | off | — | Mask | NinoCut integration toggle: blend the result with the source through the optional mask image input (white = texture result, black = source). Default off (Sapphire Mask: None). Active only when the mask input is supplied. |
| `mask_use` | Mask Use | enum | Luma | Luma / Alpha | Mask | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| `blur_mask` | Blur Mask | float | 0.05 | 0..100 | Mask | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. |
| `invert_mask` | Invert Mask | bool | off | — | Mask | When on, inverts the matte so the effect applies where the mask is black instead of white. Default off. |

## Presets

6 presets: classic_plasma (documented defaults), electric_storm, magma_veins, neon_lattice, screen_over_source, masked_pink_plasma (needs mask input).

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `classic_plasma` | Documented Sapphire defaults: white plasma lines with a blue halo on black, 4 noise octaves, 4.5 line layers, slow undulation. | all documented defaults |
| `electric_storm` | Dense high-energy blue-white arcs with a stronger, wider glow and faster phase speed. | `layers` = 8, `threshold` = 0.62, `glow_brightness` = 5, `glow_color` = [0.4,0.8,1], `phase_speed` = 2, `color` = [0.9,0.97,1], `noise_frequency` = 1.5 |
| `magma_veins` | Thick orange-red molten veins with a warm halo and slower undulation. | `noise_frequency` = 1.6, `layers` = 3.5, `threshold` = 0.35, `brightness` = 0.9, `color` = [1,0.72,0.4], `glow_brightness` = 2.5, `glow_color` = [1,0.35,0.1], `glow_width` = 1.4, `phase_speed` = 0.6 |
| `neon_lattice` | Teal neon line grid oriented by a stronger diagonal Add Grad, with fewer noise octaves. | `noise_frequency` = 0.65, `noise_octaves` = 3, `layers` = 6, `threshold` = 0.58, `add_grad` = [0.55,0.2], `color` = [0.85,1,1], `glow_color` = [0,1,0.8], `glow_brightness` = 3.5, `glow_width` = 1.1 |
| `screen_over_source` | Screens softer plasma arcs over the source/background as an opaque overlay. | `combine` = "Screen", `bg_brightness` = 0.8, `threshold` = 0.45, `glow_brightness` = 4, `output_opacity` = "All Opaque", `noise_seed` = 0.42 |
| `masked_pink_plasma` | Pink-halo plasma blended only inside the mask input regions (needs mask input and use_mask). | `use_mask` = true, `layers` = 5.5, `threshold` = 0.55, `glow_color` = [1,0.5,0.8], `color` = [1,0.95,0.9], `phase_speed` = 0.8 |

## Cost, fuel and approximations

- **Cost / fuel:** 3 mask passes (`pl_mask_prep`, `pl_mask_h`, `pl_mask_v`) plus the final shader (4 pass/shader units, limit 8). Mask passes do no sampling unless `use_mask` is on and a mask input is available; with the mask they use 1 + 5 + 5 scalar taps per pixel. The shader runs `Noise Octaves` (default 4, max 10) 2D value-noise calls per pixel plus closed-form arithmetic, with no source resampling. Larger frames and/or high Noise Octaves can exceed the NinoCut 1.8.0 budget (base 200M + 1024 fuel/pixel, cap 2B); reduce Noise Octaves or render smaller regions if fuel is exhausted.
- **Approximations and clean-room caps:**
  - Internal noise basis, exact layer/glow profiles and 0.30/0.35 glow scaling constants are clean-room definitions derived only from the documented control descriptions (the official lookup tables and kernel are not published).
  - Glow is analytic in the line profile distance rather than a spatial blur, so it costs no extra taps.
  - Parameter ranges documented as 'any' or '0 or greater' are capped in the manifest (e.g. Layers 0..64, Phase -1000..1000, Glow widths 0..8) for bounded fuel and numeric stability; internal clamps mirror them.
  - Show Frequency does not exist for this effect; all documented effect-specific controls plus the shared Combine / Input Opacity / Output Opacity / Mask controls are exposed (`use_mask` is a NinoCut integration toggle for the optional Mask input).
- **Neutral early-outs:** optional inputs are only sampled when present; the mask chain does no sampling when `use_mask` is off; the background layer falls back to the implicit source pixel when no `background` input is supplied; `Texture Only` / `Noise Only` ignores the background in the combined result. With the documented defaults the plug-in is deterministic for a given frame, frame size and parameter set (no ambient randomness).
- **Alpha / colour:** straight RGB is computed internally, Output Opacity decides alpha (Copy From Input copies source alpha), and the RGBA8 result is written premultiplied (RGB * alpha). No colour-space conversion is applied inside the effect.
- **Verification:** validated with the NinoCut SDK 1.8.0 builder (`Build.exe --check` and build) in this repository. CLI renders are validated separately by the suite harness; fuel figures above are analytic cost bounds, not measured timings.
