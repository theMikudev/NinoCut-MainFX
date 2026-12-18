# BCC Brightness Contrast

NinoCut MainFX effect `com.themikudev.mainfx.bcc_brightness_contrast`, a clean-room
remake of **Boris FX Continuum 2027 -> BCC Color and Tone -> BCC Brightness Contrast**
(catalog id `fx-bcc-bcc-color-and-tone-bcc-brightness-contrast`; the vendor doc
titles the page "BCC Brightness-Contrast").

The effect adjusts image brightness and contrast, optionally restricted to a
selection of RGB channels, and blends the result with the original source.

## Clean-room notes

The public Continuum documentation lists four Effect Controls (Brightness,
Contrast, Channels, Mix with Original) and describes their roles qualitatively.
It does not publish formulas, slider ranges or defaults. This implementation is
written from that public description only and uses the deterministic model
below; ranges, defaults and the exact curves are documented NinoCut choices.

Continuum's Pixel Chooser and integrated Mocha tracking/masking are host-side
tools that cannot be reproduced inside a sandboxed WASM effect. As a simplified
stand-in, an optional `matte` input gated by `use_matte` restricts the effect
regionally (white = full effect, black = original). Compare Mode and the BCC FX
Browser preset UI are host preview features and are not part of the effect.

## Formula (explicit NinoCut definition)

All color operations run on **straight (unpremultiplied) RGB** in 0..1:

1. **Contrast**: `gain = max(1 + contrast / 100, 0)` (contrast -100..100, default 0).
   `contrast = 0` gives gain 1 (unchanged), `-100` gives gain 0 (flattens selected
   channels to mid-gray 0.5), `+100` gives gain 2 (doubles contrast).
2. **Brightness**: additive offset `b = brightness / 100` (brightness -100..100,
   default 0), applied after the contrast scaling.
3. **Filtered value** per channel: `F = clamp((C - 0.5) * gain + 0.5 + b, 0, 1)`.
4. **Channels** (default `RGB`): the filter is applied to the selected channels
   and unselected channels pass the source through unchanged:
   `RGB` (all), `Red`, `Green`, `Blue`, `Red and Green`,
   `Red and Blue`, `Green and Blue`.
   `Difference` outputs `|F - C|` for each channel (absolute difference between
   the filtered channel and the corresponding source channel).
5. **Mix with Original** `m = mix_with_original / 100` (0..100, default 0):
   `E = mix(F_selected, C, m)`; 0 = filtered result, 100 = original source.
6. **Matte (optional)**: when `use_matte` is true, a mask
   `M = clamp(luma709(straight matte RGB) * matte_alpha, 0, 1)` is sampled nearest
   at the pixel; output becomes `mix(C, E, M)`. If no matte input is supplied the
   matte reads as zero and the image is unchanged.
7. **Output**: `RGB = clamp(E, 0, 1) * source_alpha`, `A = source_alpha` (premultiplied RGBA8).

## Alpha behavior

Alpha is never modified. RGB is unpremultiplied by the source alpha before the
tone operation and re-premultiplied afterward, so transparent pixels stay
transparent and no additive brightness fringes leak into fully transparent
areas. The matte's own alpha and straight RGB are used only to build the mask.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 0 | -100..100 (%) | Additive brightness offset in percent of full scale (offset = brightness / 100 in normalized RGB). Positive brightens, negative darkens. |
| contrast | float | 0 | -100..100 (%) | Contrast amount in percent. Multiplier gain = 1 + contrast / 100 (0 at -100 flattens to mid-gray, 1 at 0 is unchanged, 2 at +100 doubles contrast around 0.5). |
| channels | enum | "RGB" | RGB, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Difference | RGB channel selection. Named channels receive the brightness/contrast filter; Difference outputs the absolute difference between each filtered channel and its source channel. |
| mix_with_original | float | 0 | 0..100 (%) | Blends the filtered image (0) toward the original source image (100). |
| use_matte | bool | false | bool | When enabled, restricts the effect with the optional matte input (white = full effect, black = original) as a simplified stand-in for Pixel Chooser masking. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional 64x64-or-larger matte used only when `use_matte` is true; white = full effect, black = original. RGBA8 premultiplied. |

## Presets

| Preset | Description |
| --- | --- |
| `brighten` | Brightness +20. |
| `darken` | Brightness -20. |
| `high_contrast` | Contrast +35. |
| `low_contrast` | Contrast -40. |
| `red_boost` | Channels Red, Brightness +15, Contrast +20. |
| `cool_pop` | Channels Green and Blue, Brightness +10, Contrast +15. |
| `difference_view` | Channels Difference, Brightness +20, Contrast +40. |
| `half_mix` | Brightness +15, Contrast +25, Mix with Original 50. |

## Limits and cost

- Closed-form, per-pixel, deterministic; no loops. One source sample plus up to
  four nearest matte taps when `use_matte` is enabled.
- Output is RGBA8, same dimensions as the source. Selected/final straight RGB is
  clamped to 0..1 before premultiplication, so over-range highlights clip.
- All numeric parameters are clamped to their declared bounds in the shader.
- Output formats: `rgba8` only; dimensions: same as source.

## Build

`Build.exe --dir plugins\bcc_brightness_contrast --check --json` then
`Build.exe --dir plugins\bcc_brightness_contrast --json`. License MIT. Original
NinoCut DSL v3 implementation; no third-party code or assets.
