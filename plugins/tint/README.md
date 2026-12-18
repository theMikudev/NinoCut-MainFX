# Tint

NinoCut MainFX effect com.themikudev.mainfx.tint.

Maps image luminance between Map Black To and Map White To using Rec.709 luminance on unpremultiplied RGB, then blends with the original by Amount To Tint. Swap Colors exchanges the two color controls (including their components) before mapping. Alpha is preserved.

## After Effects reference
After Effects 27.0.1 -> Color Correction -> Tint (catalog fx-native-tint). Adobe controls: Map Black To, Map White To, Amount To Tint, Swap Colors. Adobe docs do not state defaults; NinoCut defaults are black, white, 100%, false.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| map_black | color | #000000 | color | Color for darkest pixels. |
| map_white | color | #ffffff | color | Color for brightest pixels. |
| amount_to_tint | float | 100.0 | 0..100 (%) | 0 = original, 100 = fully tinted. |
| swap_colors | bool | false | bool | Swap the two mapped colors. |

## Alpha / behavior
RGB math uses straight color; alpha is unchanged. Swap Colors is non-animatable; the other three controls are animatable. Deterministic per pixel.
