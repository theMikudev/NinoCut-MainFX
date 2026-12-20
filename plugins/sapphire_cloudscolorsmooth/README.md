# CloudsColorSmooth

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_cloudscolorsmooth` (catalog `fx-sapphire-cloudscolorsmooth`, vendor Boris FX Sapphire 2027, category Fractal Clouds, plug-in id S_CloudsColorSmooth, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

CloudsColorSmooth generates an opaque full-colour procedural cloud texture and optionally combines it with a background clip (optional `background` input, or the implicit source layer) using Clouds Only, Mult, Add, Screen, Difference or Overlay.

### Noise and animation (clean-room)
- **Coordinates**: frame-centred, normalised by `min(width, height)` (smaller frame dimension = 1).
- **Independent channels**: the red, green and blue channels each sum their own value-noise fBm field (NinoCut `noise2`), using seed offsets `+101`, `+211`, `+307` and constant coordinate offsets so the three fields are uncorrelated.
- **Frequency**: base spatial frequency in cycles per smaller frame dimension, clamped to `min(Frequency, 0.5 * minDim / 2^(Octaves - 1))` so the finest octave grain keeps a wavelength of at least ~2 px. Frequency Rel X multiplies only the horizontal coordinate.
- **Octaves**: documented range 1..10 with default 1; clean-room caps at **8** so a pixel costs at most 24 noise calls (3 channels x 8 octaves). Octave `i` uses frequency `f * 2^i` and amplitude `0.5^i`, normalised by the total amplitude. `seed = Seed * 53 + 3`.
- **Shift Start / Shift Speed**: `sx = ShiftStart.x + ShiftSpeed.x * time`, `sy` likewise, in frame units (1 = smaller frame dimension). The procedural texture translates without seams.
- **Contrast**: each channel's normalised noise is expanded as `n = clamp((n0 - 0.5) * 1.9 + 0.5, 0, 1)`.

### Grade (clean-room order)
1. **Brightness** multiplies all three channels.
2. **Scale Colors** multiplies each channel by its RGB triple.
3. **Saturation** scales chroma around Rec.709 luma (0 = monochrome, 10 = very intense).
4. **Offset** adds a gray value to every channel.
All stages clamp to 0..1.

### Combine, opacity and mask
- **Background layer**: sampled from the optional `background` input when supplied, otherwise the implicit source pixel; Bg Brightness multiplies it. **Input Opacity**: Normal unpremultiplies by alpha; All Opaque uses stored RGB as opaque; As Premult uses stored premultiplied RGB directly.
- **Combine** (straight channels, background B, clouds C): Clouds Only `C`; Mult `C*B`; Add `C+B`; Screen `C+B-C*B`; Difference `|C-B|`; Overlay `2*B*C` when `B < 0.5` else `1-2*(1-B)*(1-C)`.
- **Output Opacity**: All Opaque forces alpha 1; Copy From Input copies source alpha (Input Opacity All Opaque also yields alpha 1). RGB is premultiplied by output alpha.
- **Mask** (optional `mask` input, active only when NinoCut `use_mask` is on and the input is present): monochrome matte from **Mask Use** (Luma = Rec.709 of straight mask RGB; Alpha = mask alpha), blurred by **Blur Mask** (Gaussian sigma in pixels, fixed normalised 5-tap separable kernel, offsets k*sigma, weights exp(-0.5*k^2)), optionally inverted, then `mix(Source, Result, M)` (white = clouds, black = source).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 8 | 0.01..100 | Spatial frequency of the clouds; increase to zoom out, decrease to zoom in. Documented default 8, range 0.01 or greater; clean-room caps at 100 and clamps internally so the finest octave grain keeps a wavelength of roughly 2 pixels. |
| frequency_rel_x | float | 0.2 | 0.01..100 | Relative horizontal frequency of the texture. Increase to compress horizontally (stretch vertically) or decrease to stretch horizontally. Default 0.2. |
| octaves | int | 1 | 1..8 | Number of summed noise layers per channel; each octave doubles frequency and halves amplitude. Documented default 1, range 1..10; clean-room caps at 8 (3 channels x 8 = 24 noise calls per pixel) for fuel. |
| seed | float | 0.6 | 0..10000 | Initialises the deterministic noise seeds for all three channels; different values give different colour clouds, the same value repeats identically. Default 0.6. |
| shift_start | vec2 | [0, 0] | vec2 | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| shift_speed | vec2 | [0.5, 0] | vec2 | Automatic translation speed of the texture in frame units per second, added as Shift Start + Shift Speed * time. Default [0.5, 0]. |
| brightness | float | 1 | 0..8 | Scales the brightness of the result. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| scale_colors | color | [1, 1, 1] | color | Scales the colour of the result per channel; for example yellow [1, 1, 0] removes blue. Documented default rgb [1, 1, 1]; clean-room caps each channel at 8. |
| saturation | float | 1 | 0..10 | Scales colour saturation around Rec.709 luma; increase for more intense colours, 0 gives monochrome. Default 1, range 0..10. |
| offset | float | 0 | -8..2 | Adds this gray value to every channel of the result (subtracts if negative); 0 has no effect, 0.5 is middle gray, 1 is white. Default 0, range -8..2. |
| bg_brightness | float | 1 | 0..8 | Scales the Background layer brightness before combining with the clouds. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| combine | enum | Clouds Only | "Clouds Only", "Mult", "Add", "Screen", "Difference", "Overlay" | How the colour-cloud texture is combined with the Background (optional background input, else the source): Clouds Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Clouds Only. |
| input_opacity | enum | Normal | "All Opaque", "Normal", "As Premult" | How the Background/Source opacity is interpreted: All Opaque treats stored RGB as opaque, Normal unpremultiplies by alpha, As Premult uses stored premultiplied RGB. Default Normal. |
| output_opacity | enum | Copy From Input | "All Opaque", "Copy From Input" | All Opaque outputs fully opaque alpha 1; Copy From Input copies the source layer alpha. Default Copy From Input. |
| use_mask | bool | false | bool | NinoCut integration toggle: activates the optional mask image input. Default off (Sapphire Mask: None). |
| mask_use | enum | Luma | "Luma", "Alpha" | How the mask input becomes a monochrome matte: Luma uses Rec.709 luminance of straight mask RGB, Alpha uses mask alpha. Default Luma. |
| blur_mask | float | 0.05 | 0..100 | Gaussian blur sigma in pixels applied to the monochrome mask (fixed normalized 5-tap separable approximation). Default 0.05. Only used when the mask input is active. |
| invert_mask | bool | false | bool | Invert the matte after blurring so the effect applies where the mask is black instead of white. Default off. |


## Inputs and output

- `background` (optional, role background): `--effect-input background=<png>`. Falls back to the implicit source layer when omitted.
- `mask` (optional, role matte): `--effect-input mask=<png>`. Only evaluated when `use_mask` is on.
- Output: premultiplied RGBA8, same dimensions as the source (`dimensions: "same"`), no custom bounds. All float/int/color/vec2 parameters (and shift start/speed, phase and vortex rotation) are animatable; enum modes and boolean toggles are step/static.

## Presets

| Preset | Description |
| --- | --- |
| `classic_smooth` | Documented Sapphire defaults: smooth single-octave, frequency 8, rel-x 0.2, white-balanced RGB clouds drifting right at 0.5 per second. |
| `rainbow_mist` | Three-octave saturated colour mist screened over the source with an opaque output. |
| `pastel_dreams` | Soft four-octave pastel clouds lifted slightly toward white. |
| `vivid_nebula` | Five-octave magenta-weighted nebula with boosted saturation, screened over the background. |
| `sunset_silk` | Warm amber-tinted four-octave clouds overlaid on the source. |
| `lagoon` | Deep teal multi-octave clouds multiplied with the background/source. |
| `masked_color_bloom` | Saturated three-octave clouds overlaid and blended through a mask input (supply --effect-input mask=...). |

Use `--effect-preset NAME`; `--effect-params` JSON overrides apply on top. Presets that set `use_mask: true` need `--effect-input mask=<png>`; without the input the mask is inactive.

## Clean-room approximations and limits

- The internal noise basis (NinoCut deterministic value noise), seed offsets, 1.9 contrast expansion, channel grade order and 5-tap blur kernel are clean-room definitions; the public documentation only specifies documented controls and defaults.
- **Fuel**: cost is 1..8 octaves x 3 `noise2` calls per pixel (default 1 octave = 3 calls). Octaves are capped at 8 (24 calls) to stay within the per-pixel fuel budget; prefer 1-4 octaves for large frames.
- **Manifest**: schema `ninocut.plugin/v3`, id `com.themikudev.mainfx.sapphire_cloudscolorsmooth`, no `version` field, skills `["SKILL.md"]`.
- **Fuel**: fuel is deterministic per pixel (base 200M + 1024 per source pixel). All passes (3 mask passes + shader) run per pixel; the mask passes are cheap and the noise loop dominates. Octaves are clamped internally to the manifest range so fuel stays bounded.
