# Hue/Saturation

NinoCut MainFX effect `com.themikudev.mainfx.hue_saturation` (After Effects 27.0.1 Color Correction, catalog `fx-native-hue-saturation`).

Straight RGB is converted to HSL and back. Hue is wrapped 0..360 degrees; saturation is scaled by `1 + sat/100` (clamped 0..1; -100 yields grayscale); lightness moves toward 0 (negative) or 1 (positive) by `light/100`.

- **Master** controls apply to the whole image.
- **Color ranges** (Reds 0 deg, Yellows 60, Greens 120, Cyans 180, Blues 240, Magentas 300) use a fixed weight: 1.0 within +/-15 deg of the range center, falling linearly to 0 at +/-45 deg (30 deg falloff on each side). Their hue/saturation/lightness values are weighted and summed before applying.
- **Colorize** replaces hue with Colorize Hue, saturation with Colorize Saturation, and uses Rec.709 luminance as base lightness plus Colorize Lightness. Master controls are still applied afterward.

Alpha is preserved and RGB re-premultiplied. Defaults are neutral (master 0/0/0; colorize off with 200 deg / 25% / 0%; all range sliders 0).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| master_hue | float | 0 | -180..180 (degrees) | Master Hue |
| master_saturation | float | 0 | -100..100 (percent) | Master Saturation |
| master_lightness | float | 0 | -100..100 (percent) | Master Lightness |
| colorize | bool | false | bool | Colorize |
| colorize_hue | float | 200 | 0..360 (degrees) | Colorize Hue |
| colorize_saturation | float | 25 | 0..100 (percent) | Colorize Saturation |
| colorize_lightness | float | 0 | -100..100 (percent) | Colorize Lightness |
| reds_hue | float | 0 | -180..180 (degrees) | Reds Hue |
| reds_saturation | float | 0 | -100..100 (percent) | Reds Saturation |
| reds_lightness | float | 0 | -100..100 (percent) | Reds Lightness |
| yellows_hue | float | 0 | -180..180 (degrees) | Yellows Hue |
| yellows_saturation | float | 0 | -100..100 (percent) | Yellows Saturation |
| yellows_lightness | float | 0 | -100..100 (percent) | Yellows Lightness |
| greens_hue | float | 0 | -180..180 (degrees) | Greens Hue |
| greens_saturation | float | 0 | -100..100 (percent) | Greens Saturation |
| greens_lightness | float | 0 | -100..100 (percent) | Greens Lightness |
| cyans_hue | float | 0 | -180..180 (degrees) | Cyans Hue |
| cyans_saturation | float | 0 | -100..100 (percent) | Cyans Saturation |
| cyans_lightness | float | 0 | -100..100 (percent) | Cyans Lightness |
| blues_hue | float | 0 | -180..180 (degrees) | Blues Hue |
| blues_saturation | float | 0 | -100..100 (percent) | Blues Saturation |
| blues_lightness | float | 0 | -100..100 (percent) | Blues Lightness |
| magentas_hue | float | 0 | -180..180 (degrees) | Magentas Hue |
| magentas_saturation | float | 0 | -100..100 (percent) | Magentas Saturation |
| magentas_lightness | float | 0 | -100..100 (percent) | Magentas Lightness |

## Notes
Adobe documents Master Hue -180..180, Master Saturation/Lightness -100..100, Colorize controls and per-range 30-degree selection with 30-degree falloff, but not all numeric defaults or the interactive Channel Range bar as a snapshottable parameter. NinoCut exposes all six ranges simultaneously with fixed documented ranges/falloff rather than a Channel Control selector.