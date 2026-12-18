# Tritone

NinoCut MainFX effect com.themikudev.mainfx.tritone.

Maps luminance through three colors: dark_color at luminance 0, mid_color at 0.5 and bright_color at 1.0, linearly interpolating on each half. Uses Rec.709 luminance of straight RGB and blends the result with the original by Blend With Original (0 = effect, 100 = original). Alpha is preserved.

## After Effects reference
After Effects 27.0.1 -> Color Correction -> Tritone (catalog fx-native-tritone). Adobe documents three pixel-color controls (dark, midtone, bright) and Blend With Original. NinoCut names them dark_color, mid_color, bright_color; defaults are black, gray, white (Adobe does not state defaults).

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| dark_color | color | #000000 | color | Shadow color. |
| mid_color | color | #808080 | color | Midtone color. |
| bright_color | color | #ffffff | color | Highlight color. |
| blend_with_original | float | 0.0 | 0..100 (%) | 0 = effect, 100 = original. |
