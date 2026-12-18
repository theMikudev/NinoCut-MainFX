# Color Emboss

NinoCut MainFX effect `com.themikudev.mainfx.color_emboss` (After Effects 27.0.1 Stylize, catalog `fx-native-color-emboss`).

Samples straight RGB neighbor luminance at `(x + ox, y + oy)` and `(x - ox, y - oy)`, where `ox = cos(direction)*relief`, `oy = sin(direction)*relief` (0 deg = right, 90 deg = down). `grad = (lumA - lumB) * contrast/100`.
- **Color Emboss**: `rgb' = rgb + grad * 0.5` per straight channel, preserving original color.
- **Blend With Original** mixes the premultiplied effect result with the source (0 = effect, 100 = original). Alpha is preserved.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| direction | float | 135 | -360..360 (degrees) | Highlight direction: 0 = right, 90 = down. |
| relief | float | 1 | 0..10 (pixels) | Distance between the two luminance samples. |
| contrast | float | 100 | 0..500 (percent) | Contrast |
| blend_with_original | float | 0 | 0..100 (percent) | Blend With Original |

## Notes
Adobe does not publish numeric defaults or the exact kernel; NinoCut uses directional two-tap luminance derivative, defaults direction 135, relief 1, contrast 100%, blend 0. Relief capped at 10 px for bounded sampling.