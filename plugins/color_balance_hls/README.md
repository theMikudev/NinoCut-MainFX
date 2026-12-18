# Color Balance (HLS)

NinoCut MainFX effect `com.themikudev.mainfx.color_balance_hls` (After Effects 27.0.1 obsolete/compatibility Color Balance (HLS), catalog `fx-native-color-balance-hls`).

Converts straight RGB to HSL:
- **Hue**: adds degrees, wrapped to 0..1.
- **Saturation**: `s' = clamp(s * (1 + saturation/100), 0, 1)`; -100 gives grayscale, +100 doubles HSL saturation.
- **Lightness**: `l' = clamp(l + (lightness/100) * (lightness >= 0 ? 1-l : l), 0, 1)`; -100 yields black, +100 white.

Alpha is unchanged; RGB is premultiplied again. Adobe recommends Hue/Saturation for new projects, as this effect is retained for compatibility.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| hue | float | 0 | -180..180 (degrees) | Hue |
| lightness | float | 0 | -100..100 (percent) | Lightness |
| saturation | float | 0 | -100..100 (percent) | -100 produces grayscale; 0 neutral; +100 doubles HSL saturation. |

## Notes
Adobe documents -100 for grayscale saturation but not full ranges/defaults; NinoCut uses symmetric -100..100 sliders for hue-adjusted lightness/saturation with neutral defaults.