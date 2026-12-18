# Black & White

NinoCut MainFX effect `com.themikudev.mainfx.black_white` (After Effects 27.0.1 **Black & White**, Color Correction).

## Behavior
Black & White converts a color image to grayscale while controlling how individual color components are converted, with an optional tint, mirroring the After Effects Black & White effect (which is based on the Photoshop Black & White adjustment layer).

For each pixel, straight (unpremultiplied, clamped 0..1) RGB is converted to HSV:

- `V = max(r, g, b)`, `S = (V - min(r, g, b)) / V` (0 when V = 0), hue `H` in degrees (0..360).
- Six triangular hue-band weights are evaluated at the slider centers 0 deg (Reds), 60 deg (Yellows), 120 deg (Greens), 180 deg (Cyans), 240 deg (Blues) and 300 deg (Magentas):
  `w_i = max(0, 1 - |wrap(H - center_i)| / 60)` where `wrap` is the signed angular distance in (-180, 180]). At any hue at most two adjacent bands are active and their weights sum to 1.
- `target = V * (sum_i w_i * slider_i) / 100`
- `luma = 0.2126*r + 0.7152*g + 0.0722*b`
- `gray = clamp(mix(luma, target, S), 0, 1)`

Neutral pixels (S = 0) keep their exact gray value (`luma == V`). Fully saturated pure hues convert to `V * slider/100`: with the defaults pure red becomes 0.40 gray, yellow 0.60, green 0.40, cyan 0.60, blue 0.20 and magenta 0.80. Partially saturated colors blend linearly between Rec.709 luma and the hue-band target by HSV saturation.

When **Tint** is enabled, each channel is multiplied by the chosen tint color: `out = gray * tint_color`. Black stays black and white maps to the tint color. Alpha is preserved and RGB is re-premultiplied by the unchanged alpha.

## NinoCut choices (Adobe does not document these)
- Adobe documents the per-color-component controls and Tint only generically (no control names, defaults, ranges or formulas). NinoCut exposes the six Photoshop Black & White sliders `reds`, `yellows`, `greens`, `cyans`, `blues`, `magentas` with the Photoshop defaults 40 / 60 / 40 / 60 / 20 / 80 % and the Photoshop slider range -200..300 %.
- The conversion formula above is NinoCut's own closed-form HSV hue-band model; it is not a pixel-exact reproduction of Photoshop/AE internals.
- Default Tint Color is `#b0895c` (warm sepia); the tint is applied as a multiplicative black-to-tint-color ramp.
- Working space is straight (unpremultiplied) RGB clamped to 0..1; output is RGBA8 premultiplied, clamping is left to the host output stage. Works on 8-bpc sources only (NinoCut RGBA8 input).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| reds | float | 40 | -200..300 (percent) | Grayscale target for red hues (0 deg): scales the value of fully saturated red pixels. 40 renders pure red at 0.40 gray; 0 renders it black; 100 renders it at full value. |
| yellows | float | 60 | -200..300 (percent) | Grayscale target for yellow hues (60 deg). |
| greens | float | 40 | -200..300 (percent) | Grayscale target for green hues (120 deg). |
| cyans | float | 60 | -200..300 (percent) | Grayscale target for cyan hues (180 deg). |
| blues | float | 20 | -200..300 (percent) | Grayscale target for blue hues (240 deg). |
| magentas | float | 80 | -200..300 (percent) | Grayscale target for magenta hues (300 deg). |
| tint | bool | false | bool | When enabled, multiplies the grayscale result by tint_color so white maps to the tint color and black stays black. |
| tint_color | color | "#b0895c" | color | Tint color used when Tint is enabled. |

## Presets
| Preset | Description |
| --- | --- |
| `default` | Default Photoshop-style mix, no tint. |
| `high_contrast` | Lighter warm colors and darker cool colors. |
| `red_filter` | Reds/yellows bright, greens/blues darker. |
| `infrared` | Warm tones and greens very bright, blues very dark. |
| `sepia_tint` | Defaults-like mix with Tint enabled and sepia tint color. |

## Notes and limitations
- Works per pixel, closed-form, no loops or buffers; very cheap in the 200M-fuel WASM budget.
- The tint color is a color parameter; if animated, the host interpolates its components.
- No `amount`/blend-with-original control exists in the documented AE Black & White effect, so none is exposed.
