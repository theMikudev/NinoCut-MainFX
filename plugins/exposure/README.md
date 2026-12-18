# Exposure

NinoCut MainFX effect `com.themikudev.mainfx.exposure` (After Effects 27.0.1 Color Correction, catalog `fx-native-exposure`).

## Behavior
By default the effect works in linear light:
1. Convert straight sRGB channel `c` to linear: `c <= 0.04045 ? c/12.92 : ((c+0.055)/1.055)^2.4`.
2. Combine Master and channel values: exposure `ev = master_exposure + channel_exposure` (stops), offset `off = master_offset + channel_offset` (linear units), gamma `gam = master_gamma * channel_gamma`.
3. Apply `lin' = (lin * 2^ev + off) ^ (1 / gam)` (clamped at 0 before pow).
4. Convert back to sRGB (negative values clamped to 0) and clamp 0..1.

With **Bypass Linear Light Conversion** the same steps run directly on raw sRGB-encoded values (no linearize/delinearize), matching After Effects' bypass behavior. Alpha is preserved and RGB is re-premultiplied.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| master_exposure | float | 0 | -10..10 (stops) | Master Exposure |
| master_offset | float | 0 | -1..1 | Master Offset |
| master_gamma | float | 1 | 0.1..4 | Master Gamma Correction |
| red_exposure | float | 0 | -10..10 (stops) | Red Exposure |
| red_offset | float | 0 | -1..1 | Red Offset |
| red_gamma | float | 1 | 0.1..4 | Red Gamma Correction |
| green_exposure | float | 0 | -10..10 (stops) | Green Exposure |
| green_offset | float | 0 | -1..1 | Green Offset |
| green_gamma | float | 1 | 0.1..4 | Green Gamma Correction |
| blue_exposure | float | 0 | -10..10 (stops) | Blue Exposure |
| blue_offset | float | 0 | -1..1 | Blue Offset |
| blue_gamma | float | 1 | 0.1..4 | Blue Gamma Correction |
| bypass_linear_light | bool | false | bool | When on, applies exposure math to raw sRGB-encoded values instead of linearizing first. |

## Notes
Adobe does not publish numeric ranges or defaults; NinoCut uses 0 stops, 0 offset, gamma 1 and combines master + individual channels additively/multiplicatively as documented above. RGBA8 output clamps to 0..1.