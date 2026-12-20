# CloudsMultColor

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_cloudsmultcolor` (catalog `fx-sapphire-cloudsmultcolor`, vendor Boris FX Sapphire 2027, category Fractal Clouds, plug-in id S_CloudsMultColor, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

CloudsMultColor generates a grayscale fractal cloud texture like Sapphire Clouds and tints it with an additional independent colour-noise texture. It optionally combines the result with a background clip (optional `background` input, or the implicit source layer) using Clouds Only, Mult, Add, Screen, Difference or Overlay.

### Base clouds (clean-room)
- **Coordinates / frequency**: frame-centred, normalised by `min(width, height)`; effective base frequency `min(Frequency, 0.5 * minDim / 2^(Octaves - 1))` keeps the finest octave grain at >= ~2 px. Frequency Rel X multiplies only x.
- **Octaves**: documented 1..10 with default 8; clean-room caps at **8** for fuel. Octave `i` uses `noise2` (or `noise3` when Boiling Mode is on) at frequency `f * 2^i`, amplitude `0.5^i`, seed `Seed * 53 + 3 + i * 17.31`, normalised by total amplitude and expanded with `clamp((n - 0.5) * 1.9 + 0.5, 0, 1)` to obtain the cloud luminance `L`.
- **Boiling Mode**: third noise dimension `z_i = time * BoilSpeed * (0.35 + 1.3 * BoilDetails * i / max(Octaves - 1, 1)) + i * 7.3`. Boil Details / Boil Speed have no effect when Boiling Mode is off.
- **Shift Start / Shift Speed**: translate the procedural coordinates by `ShiftStart + ShiftSpeed * time` in frame units.

### Colour-noise tint and grade (clean-room)
- **Colour noise**: three independent 2D fBm fields (R/G/B) at `Color Freq` and `Color Freq Relx`, seeded from `Color Seed * 53 + 3` with offsets `+401`, `+503`, `+607` and coordinate offsets. Documented 1..10 octaves with default 1; clean-room caps at **6** for fuel. Each channel is contrast-expanded to `c` in 0..1.
- **Tint**: `tint_c = (0.35 + 1.3 * c_c) * ColorNoiseColor_c`; the multiplier is `mix(1, tint_c, Color Amount)` (0 = neutral, 1 = full tint, larger values extrapolate), floored at 0. Output colour = `L * multiplier * Brightness * Color_c`, plus `Offset`, clamped to 0..1.

### Combine, opacity and mask
- **Background layer** from the optional `background` input or the source pixel, scaled by Bg Brightness. **Input Opacity**: Normal unpremultiplies by alpha; All Opaque uses stored RGB as opaque; As Premult uses stored premultiplied RGB.
- **Combine** (straight channels, background B, texture T): Clouds Only `T`; Mult `T*B`; Add `T+B`; Screen `T+B-T*B`; Difference `|T-B|`; Overlay `2*B*T` when `B < 0.5` else `1-2*(1-B)*(1-T)`.
- **Output Opacity**: All Opaque forces alpha 1; Copy From Input copies source alpha. RGB is premultiplied by output alpha.
- **Mask** (optional `mask` input, active when `use_mask` is on and the input is present): Mask Use Luma/Alpha, Blur Mask (Gaussian sigma in px, fixed normalised 5-tap separable kernel), Invert Mask, then `mix(Source, Result, M)` (white = effect, black = source).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 2 | 0.01..100 | Spatial frequency of the clouds; increase to zoom out, decrease to zoom in. Documented default 2, range 0.01 or greater; clean-room caps at 100 and clamps internally so the finest octave grain keeps a wavelength of roughly 2 pixels. |
| frequency_rel_x | float | 0.4 | 0.01..100 | Relative horizontal frequency of the texture. Increase to compress horizontally (stretch vertically) or decrease to stretch horizontally. Default 0.4. |
| octaves | int | 8 | 1..8 | Number of summed noise layers for the cloud texture; each octave doubles frequency and halves amplitude. Documented default 8, range 1..10; clean-room caps at 8 for fuel. |
| seed | float | 0.234 | 0..10000 | Initialises the deterministic noise seed of the base clouds; different values give different clouds, the same value repeats identically. Default 0.234. |
| boiling_mode | bool | false | bool | When on, the clouds evolve (boil) smoothly over time using a third noise dimension. Default off. |
| boil_details | float | 0.55 | 0..1 | Amount of fine high-frequency detail in the boiling motion; 0 evolves all octaves together smoothly, 1 makes high-frequency octaves evolve faster and noisier. Default 0.55; only used when Boiling Mode is on. |
| boil_speed | float | 1 | -8..8 | Speed of cloud boiling over time; 0 gives no boiling. Default 1. Documented range any; clean-room caps at -8..8. Only used when Boiling Mode is on. |
| color_amount | float | 0.5 | 0..8 | Amplitude of the colour tinting: 0 leaves the clouds neutral, 1 applies the full colour-noise tint, larger values extrapolate the tint. Default 0.5. |
| color_freq | float | 1 | 0.01..100 | Frequency of the colour noise; increase for finer colour variation, decrease for softer colour changes. Default 1. Documented range 0.01 or greater; clean-room caps at 100 (and internally so the finest colour octave grain keeps ~2 px). |
| color_freq_relx | float | 0.4 | 0.01..100 | Relative horizontal frequency of the colour noise. Increase to compress horizontally, decrease to stretch horizontally. Default 0.4. |
| color_octaves | int | 1 | 1..6 | Number of octaves of colour noise per channel. Documented default 1, range 1..10; clean-room caps at 6 for fuel (base + 3 colour channels stay bounded). |
| color_seed | float | 0.345 | 0..10000 | Random seed used for the colour noise; different values give different tints, the same value repeats identically. Default 0.345. |
| shift_start | vec2 | [0, 0] | vec2 | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| shift_speed | vec2 | [0.5, 0] | vec2 | Automatic translation speed of the texture in frame units per second, added as Shift Start + Shift Speed * time. Default [0.5, 0]. |
| brightness | float | 1 | 0..8 | Scales the brightness of the result. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| color | color | [1, 1, 1] | color | Scales the colour of the result per channel. Documented default rgb [1, 1, 1]; clean-room caps each channel at 8. |
| color_noise_color | color | [1, 1, 1] | color | Scales the colour of the noise used for tinting. Documented default rgb [1, 1, 1]; clean-room caps each channel at 8. |
| offset | float | 0 | -8..8 | Adds this gray value to every channel of the result (subtracts if negative); 0 has no effect, 0.5 is middle gray, 1 is white. Default 0. Documented range any; clean-room caps at -8..8. |
| bg_brightness | float | 1 | 0..8 | Scales the Background layer brightness before combining with the clouds. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| combine | enum | Clouds Only | "Clouds Only", "Mult", "Add", "Screen", "Difference", "Overlay" | How the tinted-cloud texture is combined with the Background (optional background input, else the source): Clouds Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Clouds Only. |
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
| `classic_multcolor` | Documented Sapphire defaults: 8-octave grayscale clouds with a single-octave 0.5-amplitude colour tint drifting right. |
| `boiling_aurora` | Six-octave boiling clouds tinted with three-octave colour noise and screened over the background. |
| `toxic_plasma` | Green-weighted high-frequency four-octave tint over six-octave clouds, screened opaque. |
| `rose_quartz` | Pink-tinted five-octave clouds overlaid on the source. |
| `deep_ocean` | Blue-tinted clouds multiplied with the background/source at reduced brightness. |
| `magma_tint` | Six-octave ember-tinted clouds with three colour octaves, overlaid on the source. |
| `masked_tint` | Tinted six-octave clouds overlaid and blended through a mask input (supply --effect-input mask=...). |

Use `--effect-preset NAME`; `--effect-params` JSON overrides apply on top. Presets that set `use_mask: true` need `--effect-input mask=<png>`; without the input the mask is inactive.

## Clean-room approximations and limits

- The value-noise basis, seed offsets, 1.9 contrast expansion, tint formula `(0.35 + 1.3*c)` around neutral 1.0 and the 5-tap blur kernel are clean-room definitions; official documentation only gives the controls, defaults and qualitative descriptions.
- **Fuel**: default 8 base octaves + 3 colour `noise2` calls per colour octave (default 1) = 11 noise calls per pixel; caps are 8 base octaves and 6 colour octaves (worst case 8 + 18 = 26 calls per pixel), with boiling using `noise3`. Prefer fewer octaves on large frames.
- **Manifest**: schema `ninocut.plugin/v3`, id `com.themikudev.mainfx.sapphire_cloudsmultcolor`, no `version` field, skills `["SKILL.md"]`.
- **Fuel**: fuel is deterministic per pixel (base 200M + 1024 per source pixel). All passes (3 mask passes + shader) run per pixel; the mask passes are cheap and the noise loop dominates. Octaves are clamped internally to the manifest range so fuel stays bounded.
