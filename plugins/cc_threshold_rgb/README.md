# CC Threshold RGB

NinoCut MainFX effect `com.themikudev.mainfx.cc_threshold_rgb` (After Effects 27.0.1 CC Threshold RGB, catalog `fx-native-cc-threshold-rgb`).

Each straight RGB channel is compared against its threshold (normalized 0..1, default 0.5): at or above becomes 1.0 for that channel, below becomes 0.0. Invert Red/Green/Blue Channel replaces the channel value with 1-value before comparison. Alpha is preserved. Blend w. Original mixes the premultiplied effect with the original (0 = effect, 100 = original).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| red_threshold | float | 0.5 | 0..1 | Red Threshold |
| green_threshold | float | 0.5 | 0..1 | Green Threshold |
| blue_threshold | float | 0.5 | 0..1 | Blue Threshold |
| invert_red | bool | false | bool | Invert Red Channel |
| invert_green | bool | false | bool | Invert Green Channel |
| invert_blue | bool | false | bool | Invert Blue Channel |
| blend_with_original | float | 0 | 0..100 (percent) | Blend w. Original |

## Notes
Adobe does not publish numeric defaults or bounds; NinoCut uses normalized thresholds defaulting to 0.5.