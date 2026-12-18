# CC Image Wipe

NinoCut MainFX effect `com.themikudev.mainfx.cc_image_wipe`, ported from After Effects 27.0.1 Transition -> Cycore -> CC Image Wipe (catalog `fx-native-cc-image-wipe`). Two-input transition: **source** is the outgoing image, **`to`** (`--effect-input to=<path>`) is the revealed underlying image, and the required **`layer`** input (`--effect-input layer=<path>`) is the gradient layer (the AE "Layer" control).

## Behavior and formulas

- **Channel value `h`** is sampled from the layer image at the same pixel coordinates as the source (the DSL does not expose extra-input dimensions, so NinoCut assumes the layer image is aligned pixel-for-pixel with the source; resample/pad it to the source size first if needed). Bilinear filtering, clamp wrap.
  - Red / Green / Blue / Alpha: the premultiplied RGBA8 channel values from the layer input.
  - Remaining channels use straight (unpremultiplied) RGB, `sc = clamp(c / alpha, 0, 1)` with 0 when `alpha <= 1e-5`:
    - **Luminance**: Rec.709 `0.2126*R + 0.7152*G + 0.0722*B`.
    - **Lightness**: `(max(R,G,B) + min(R,G,B)) / 2` (HSL lightness).
    - **Hue**: HSV hue mapped to 0..1: `0` when the range `d = max-min <= 1e-5`; red max: `mod((G-B)/d, 6)/6`; green max: `((B-R)/d + 2)/6`; blue max: `((R-G)/d + 4)/6`.
    - **Saturation**: HSV saturation `(max-min)/max`, or 0 when `max <= 1e-5`.
- **Blur** `b` (0..100 px): when `b > 0.01`, the channel value is a 5-tap cross blur computed on the layer: center tap weight 0.36, four axis taps at `±0.75*b` px weight 0.16 each (weights sum to 1). Each tap evaluates the selected channel including its own RGBA sample. At 0 only the center tap is evaluated. Higher values cost proportionally more (5x taps).
- **Gradient**: `v = 1 - h` when Inverse Gradient is checked, else `v = h` (`h` clamped 0..1).
- **Progress**: `c = clamp(completion, 0, 100)/100`. Endpoints are exact: `c <= 1e-6 -> mask 0` (source), `c >= 1 - 1e-6 -> mask 1` (`to`).
- **Softness** `s = clamp(border_softness, 0, 100)/100`; if **Auto Softness** is enabled `s = min(1, s + 0.08)`.
  - `s = 0`: hard cutoff `mask = (v <= c) ? 1 : 0`.
  - `s > 0`: `mask = 1 - smoothstep(c - s, c, v)`. Border Softness is the normalized progress width of the blending band (100% = full channel range); it is not a pixel radius, matching the manual's dimensionless softness.
- Output is the premultiplied RGBA mix `mix(source, to, mask)`.

### Auto Softness limitation
The Cycore manual describes Auto Softness as adapting border softness to Completion speed with adaptive motion blur, useful only while Completion is animated. NinoCut effects are stateless per frame and cannot measure the speed of Completion; Auto Softness is therefore approximated deterministically as an extra +8% softness band whenever it is enabled.

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Outgoing image. |
| to | image | yes | Incoming image revealed by the wipe. |
| layer | map | yes | Gradient layer image; its selected Property channel drives the wipe. |

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| completion | float | 0 | 0..100 (percent) | Completion percentage of the transition; animate 0..100. |
| border_softness | float | 10 | 0..100 (percent) | Softness/blur of the transition edge. 0 = hard cutoff; 100 = full channel range blends smoothly. |
| auto_softness | bool | false | bool | Adds an extra 8% adaptive softness band to the transition edge (stateless approximation of adaptive motion blur). |
| property | enum | "Luminance" | Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation | Channel of the layer image used as the wipe gradient. |
| blur | float | 0 | 0..100 (pixels) | Blur radius applied to the selected gradient channel before thresholding (0 = off; 5-tap cross blur). |
| inverse_gradient | bool | false | bool | Inverts the gradient so high channel values reveal earlier. |

## Presets
- **luma_soft**: 50% luminance wipe with a soft edge.
- **red_hard**: 35% hard red-channel wipe.
- **inverse_blur**: 50% inverted lightness wipe with a blurred gradient.
- **alpha_auto**: 50% alpha-channel wipe with auto softness.
- **saturation_soft**: 60% saturation-channel wipe with wide soft edge.
- **full**: Fully on the to image.

## Notes and limits
The CycoreFX HD 1.8.9 manual documents the controls and the eight Property options but no numeric defaults, ranges, channel formulas or blur kernel. NinoCut defaults are NinoCut choices: Completion 0, Border Softness 10%, Auto Softness off, Property Luminance, Blur 0, Inverse Gradient off. Channel formulas follow standard Rec.709/HSV definitions. Blur is capped at 100 px and implemented as a 5-tap cross approximation. Max 20 bilinear layer taps per pixel when blur is active, 4 when off, plus one tap per channel on `to`.