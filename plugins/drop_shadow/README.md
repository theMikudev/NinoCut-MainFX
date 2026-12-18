# Drop Shadow

NinoCut MainFX effect `com.themikudev.mainfx.drop_shadow` (After Effects 27.0.1 Perspective, catalog `fx-native-drop-shadow`).

The shadow is generated from the layer's alpha channel only:
1. Shift alpha by `(-dx, -dy)` where `dx = sin(direction)*distance`, `dy = -cos(direction)*distance` (0 deg = up, 90 deg = right, 135 deg = down-right, matching AE's default down-right direction). Samples outside the layer are transparent.
2. Blur the shifted alpha with a separable 5-tap Gaussian (sigma = Softness, 0..50 px; offsets -2*sigma..+2*sigma, normalized weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353]), two rgba32f passes.
3. Multiply shadow alpha by Opacity/100 and Shadow Color alpha; shadow RGB = Shadow Color RGB * shadow alpha.
4. Composite source OVER shadow: `out_rgb = src_rgb + shadow_rgb*(1-src_a)`, `out_a = src_a + shadow_a*(1-src_a)`.

**Shadow Only** outputs the premultiplied shadow alone. Because NinoCut output dimensions remain the layer size, shadows shifted beyond the frame are clipped. Softness is capped at 50 px; distance at 1000 px.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| shadow_color | color | "#000000" | color | Shadow Color |
| opacity | float | 50 | 0..100 (percent) | Opacity |
| direction | float | 135 | -360..360 (degrees) | 0 = up, 90 = right, 135 = down-right, 180 = down. |
| distance | float | 5 | 0..1000 (pixels) | Distance |
| softness | float | 5 | 0..50 (pixels (Gaussian sigma)) | Softness |
| shadow_only | bool | false | bool | Shadow Only |

## Notes
Adobe does not publish defaults/ranges; NinoCut uses color #000000, opacity 50%, direction 135, distance 5 px, softness 5 px, shadow_only false. Gaussian blur is a NinoCut implementation choice for the documented soft-edged alpha shadow.