# Photo Filter

NinoCut MainFX effect `com.themikudev.mainfx.photo_filter` (After Effects 27.0.1 Color Correction, catalog `fx-native-photo-filter`).

Applies a colored photographic filter: `rgb' = rgb * (1 - density + density * filterColor)` per channel on straight RGB. Filter presets use these RGB filter colors:

| Preset | Hex | RGB |
| --- | --- | --- |
| Warming Filter (85) | #EC8A00 | 0.92549, 0.54118, 0.0 |
| Cooling Filter (80) | #006DFF | 0.0, 0.42745, 1.0 |
| Warming Filter (81) | #ECBA00 | 0.92549, 0.72941, 0.0 |
| Cooling Filter (82) | #00B5FF | 0.0, 0.70980, 1.0 |
| Individual Colors | Color parameter | user color |

With **Preserve Luminosity** on, output is scaled by `luma_in / luma_out` (Rec.709) so overall brightness is kept. Result is clamped and re-premultiplied by alpha.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| filter | enum | "Warming Filter (85)" | Warming Filter (85), Cooling Filter (80), Warming Filter (81), Cooling Filter (82), Individual Colors | Preset filter color or Individual Colors to use the Color parameter. |
| color | color | "#ec8a00" | color | Filter color used when Filter is Individual Colors. |
| density | float | 25 | 0..100 (percent) | Amount of filter color applied. |
| preserve_luminosity | bool | true | bool | Rescales filtered RGB to keep Rec.709 luminance. |

## Notes
Preset filter RGB constants are NinoCut choices (Adobe documents the preset names, not their numeric RGB values). Density is 0..100% (default 25%).