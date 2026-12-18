# CC Toner

NinoCut MainFX effect `com.themikudev.mainfx.cc_toner` (After Effects 27.0.1 CC Toner, catalog `fx-native-cc-toner`).

Luminance (Rec.709 of straight RGB) selects a color along the active tone palette:
- **Duotone**: linear blend from Shadows (luma 0) to Highlights (luma 1).
- **Tritone**: Shadows at 0, Midtones at 0.5, Highlights at 1, linear in each half.
- **Pentone**: Shadows at 0, Darktones at 0.25, Midtones at 0.5, Brights at 0.75, Highlights at 1.

Alpha is preserved and the mapped RGB is re-premultiplied. Blend w. Original mixes the premultiplied effect with the source (0 = effect, 100 = original).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| tones | enum | "Tritone" | Duotone, Tritone, Pentone | Number of mapped tone stops. |
| shadows | color | "#000000" | color | Shadows |
| darktones | color | "#404040" | color | Darktones |
| midtones | color | "#808080" | color | Midtones |
| brights | color | "#bfbfbf" | color | Brights |
| highlights | color | "#ffffff" | color | Highlights |
| blend_with_original | float | 0 | 0..100 (percent) | Blend w. Original |
