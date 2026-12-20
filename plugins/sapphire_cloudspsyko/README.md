# CloudsPsyko

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_cloudspsyko` (catalog `fx-sapphire-cloudspsyko`, vendor Boris FX Sapphire 2027, category Fractal Clouds, plug-in id S_CloudsPsyko, Render menu). Built only from the public Boris FX documentation summary, documented inputs and the documented control table. No Sapphire source code was copied; internal formulas are clean-room definitions documented below.

## Behaviour

CloudsPsyko generates a procedural fractal cloud texture and passes it through a colourising process. Shift Speed moves the pattern automatically over time, while Phase Speed makes the colours rotate over time. It optionally combines with a background clip (optional `background` input, or the implicit source layer) using Clouds Only, Mult, Add, Screen, Difference or Overlay.

### Luminance clouds (clean-room)
- **Coordinates**: frame-centred, normalised by `min(width, height)`. **Frequency** is clamped by `min(Frequency, 0.5 * minDim / 2^(Octaves-1))` so the finest octave grain stays >= ~2 px; Frequency Rel X scales x only.
- **Octaves**: documented 1..10 with default 8; clean-room caps at **8** for fuel. Octave `i`: `noise2` (or `noise3` when Boiling Mode is on) at `(u + sx, v + sy) * f * 2^i`, amplitude `0.5^i`, seed `Seed * 53 + 3 + i * 17.31`. Normalised and contrast-expanded `L = clamp((n - 0.5) * 1.9 + 0.5, 0, 1)`.
- **Boiling Mode**: third noise dimension `z_i = time * BoilSpeed * (0.35 + 1.3 * BoilDetails * i / max(Octaves-1,1)) + i * 7.3`.
- **Shift Start / Shift Speed**: translate coordinates by `ShiftStart + ShiftSpeed * time` in frame units.

### Psyko colouriser (clean-room)
- Turns are used for phase: `phase = Phase Start + Phase Speed * time` (1 turn = full RGB cycle), spatial term `s = Color Freq * ((u + sx) + 0.35 * (v + sy))`.
- Three sine colour waves, staggered by 1/3 turn: `wave_R = 0.5 + 0.5*sin(2pi*(s*FreqRed + phase))`, `wave_G` with `+1/3` turn, `wave_B` with `+2/3` turn. Each channel weight is `0.35 + 1.3 * wave_c`.
- Colour = `L * weight_c * Brightness * ScaleColor_c`, then **Saturation** around Rec.709 luma (0..10), then **Offset** (gray add), clamped to 0..1. With equal RGB frequencies the three 120-degree-staggered waves cycle through the spectrum; Freq Red/Green/Blue set each channel's cycles.

### Combine, opacity and mask
- **Background** from the optional `background` input or source, scaled by Bg Brightness; **Input Opacity** Normal / All Opaque / As Premult; **Combine** Clouds Only/Mult/Add/Screen/Difference/Overlay (Overlay uses background as base); **Output Opacity** All Opaque or Copy From Input. RGB premultiplied by output alpha.
- **Mask** (optional `mask` input, active when `use_mask` is on and present): Mask Use Luma/Alpha, Blur Mask (Gaussian sigma in px, fixed normalised 5-tap separable kernel), Invert Mask, then `mix(Source, Result, M)` (white = effect, black = source).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 2 | 0.01..100 | Spatial frequency of the clouds; increase to zoom out, decrease to zoom in. Documented default 2, range 0.01 or greater; clean-room caps at 100 and clamps internally so the finest octave grain keeps a wavelength of roughly 2 pixels. |
| frequency_rel_x | float | 0.4 | 0.01..100 | Relative horizontal frequency of the texture. Increase to compress horizontally (stretch vertically) or decrease to stretch horizontally. Default 0.4. |
| octaves | int | 8 | 1..8 | Number of summed noise layers; each octave doubles frequency and halves amplitude. Documented default 8, range 1..10; clean-room caps at 8 for fuel. |
| seed | float | 0.23 | 0..10000 | Initialises the deterministic noise seed; different values give different clouds, the same value repeats identically. Default 0.23. |
| boiling_mode | bool | false | bool | When on, the clouds evolve (boil) smoothly over time using a third noise dimension. Default off. |
| boil_details | float | 0.55 | 0..1 | Amount of fine high-frequency detail in the boiling motion; 0 evolves all octaves together smoothly, 1 makes high-frequency octaves evolve faster and noisier. Default 0.55; only used when Boiling Mode is on. |
| boil_speed | float | 1 | -8..8 | Speed of cloud boiling over time; 0 gives no boiling. Default 1. Documented range any; clean-room caps at -8..8. Only used when Boiling Mode is on. |
| color_freq | float | 4 | 0.01..100 | Frequency of the colour pattern; increase for a busier texture with more cycles through the spectrum. Default 4, range 0.01 or greater; clean-room caps at 100. |
| freq_red | float | 1 | 0..100 | Spatial frequency multiplier of the red colour wave component; increase for more cycles in red. Default 1, range 0 or greater; clean-room caps at 100. |
| freq_green | float | 1.1 | 0..100 | Spatial frequency multiplier of the green colour wave component; increase for more cycles in green. Default 1.1, range 0 or greater; clean-room caps at 100. |
| freq_blue | float | 1.2 | 0..100 | Spatial frequency multiplier of the blue colour wave component; increase for more cycles in blue. Default 1.2, range 0 or greater; clean-room caps at 100. |
| shift_start | vec2 | [0, 0] | vec2 | Translation offset of the texture in frame units (1 = smaller frame dimension). Default [0, 0]. |
| shift_speed | vec2 | [0.5, 0] | vec2 | Automatic translation speed of the texture in frame units per second, added as Shift Start + Shift Speed * time. Default [0.5, 0]. |
| phase_start | float | -0.5 | -1000..1000 | Phase offset of the colour waves in turns (1 turn = one full RGB cycle). Default -0.5. Documented range any; clean-room caps at -1000..1000. |
| phase_speed | float | 0.3 | -100..100 | Phase speed of the colour waves in turns per second; non-zero animates the colour pattern for a boiling look. Default 0.3. Documented range any; clean-room caps at -100..100. |
| brightness | float | 1 | 0..8 | Scales the brightness of the result. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| scale_color | color | [1, 1, 1] | color | Scales the colour of the result per channel; for example yellow [1, 1, 0] removes blue. Documented default rgb [1, 1, 1]; clean-room caps each channel at 8. |
| saturation | float | 1 | 0..10 | Scales the strength of the colours around Rec.709 luma; increase for more intense colours, 0 renders monochrome. Default 1, range 0..10 (clean-room cap). |
| offset | float | 0 | -8..8 | Adds this gray value to every channel of the result (subtracts if negative); 0 has no effect, 0.5 is middle gray, 1 is white. Default 0. Documented range any; clean-room caps at -8..8. |
| bg_brightness | float | 1 | 0..8 | Scales the Background layer brightness before combining with the clouds. Default 1. Documented range 0 or greater; clean-room caps at 8. |
| combine | enum | Clouds Only | "Clouds Only", "Mult", "Add", "Screen", "Difference", "Overlay" | How the psyko-coloured texture is combined with the Background (optional background input, else the source): Clouds Only ignores the background; Mult/Add/Screen/Difference/Overlay blend the straight channels with Overlay using the background as base. Default Clouds Only. |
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
| `classic_psyko` | Documented Sapphire defaults: 8-octave clouds with colour waves cycling at frequency 4 and phase speed 0.3 turns per second. |
| `boiling_trip` | Six-octave boiling clouds with faster colour cycling, screened opaque over the background. |
| `liquid_rainbow` | Smooth four-octave clouds with slower, widely spread red/green/blue wave frequencies. |
| `acid_solarize` | Busy high-contrast colour waves with boosted saturation and a negative offset, output opaque. |
| `pastel_groove` | Low-octave, low-saturation pastel colour waves lifted toward white. |
| `neon_pulse` | Fast-cycling five-octave neon waves added onto the background/source with an opaque output. |
| `masked_meltdown` | Six-octave high-frequency colour waves overlaid and blended through a mask input (supply --effect-input mask=...). |

Use `--effect-preset NAME`; `--effect-params` JSON overrides apply on top. Presets that set `use_mask: true` need `--effect-input mask=<png>`; without the input the mask is inactive.

## Clean-room approximations and limits

- The documented controls do not publish the colourising formula; the 1/3-turn staggered sine waves, `0.35 + 1.3*wave` weighting, 1.9 contrast expansion and 5-tap blur kernel are clean-room definitions chosen to match the documented behaviour (Color Freq cycles, Freq Red/Green/Blue channel cycles, Phase Start/Speed rotating colours).
- **Fuel**: 1..8 octaves (default 8) = 1 `noise2` call per octave per pixel (`noise3` when boiling) plus 3 cheap `sin` calls. Capped at 8 octaves for fuel.
- **Manifest**: schema `ninocut.plugin/v3`, id `com.themikudev.mainfx.sapphire_cloudspsyko`, no `version` field, skills `["SKILL.md"]`.
- **Fuel**: fuel is deterministic per pixel (base 200M + 1024 per source pixel). All passes (3 mask passes + shader) run per pixel; the mask passes are cheap and the noise loop dominates. Octaves are clamped internally to the manifest range so fuel stays bounded.
