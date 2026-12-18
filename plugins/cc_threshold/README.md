# CC Threshold

NinoCut MainFX effect `com.themikudev.mainfx.cc_threshold`, ported from After Effects 27.0.1 -> Stylize / Cycore -> CC Threshold (catalog `fx-native-cc-threshold`).

## Behavior
- **Channel Luminance**: Rec.709 luminance of straight RGB; output is premultiplied black/white and alpha is preserved.
- **Channel RGB**: each additive channel is thresholded independently, producing a colorful posterized/black result; alpha is preserved.
- **Channel Saturation**: HSV saturation `(max-min)/max`; output is premultiplied black/white and alpha is preserved.
- **Channel Alpha**: alpha is thresholded to 0 or 1; straight RGB is preserved and re-premultiplied by the new alpha.
- **Invert** flips the selected channel before comparing with **Threshold** (0..1).
- **Blend w. Original** mixes the premultiplied effect result with the premultiplied source (0 = full effect, 100 = original).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| threshold | float | 0.5 | 0..1 | Normalized channel threshold. Lower values turn more pixels white; higher values turn more pixels black. |
| channel | enum | "Luminance" | Luminance, RGB, Saturation, Alpha | Channel information the threshold is applied to. |
| invert | bool | false | bool | Inverts the selected channel before thresholding. |
| blend_with_original | float | 0 | 0..100 (percent) | 0 = full effect, 100 = original source layer. |

## Notes
After Effects derives the Threshold range from the current pixel-value view and has no documented numeric default. NinoCut uses a normalized 0..1 threshold with default 0.5; lowest values yield white and highest values yield black as documented. Further details are in README.md and SKILL.md.
