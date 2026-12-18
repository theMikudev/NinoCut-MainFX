# Twirl

NinoCut MainFX effect `com.themikudev.mainfx.twirl` (After Effects 27.0.1 Distort, catalog `fx-native-twirl`).

For each pixel, `fall = clamp(1 - distance(center)/radius, 0, 1)` and rotation `a = angle * fall^2`. Positive Angle rotates content clockwise; negative counterclockwise. Sample coordinates are rotated by `-a` around the center and sampled with bilinear filtering and clamped edges from the premultiplied source (alpha twists with the image). Pixels beyond Twirl Radius are unchanged.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| angle | float | 50 | -360..360 (degrees) | Positive values rotate clockwise; negative counterclockwise. |
| twirl_radius | float | 100 | 0..2000 (pixels) | Distance from center where twirl fades out. |
| center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Twirl center in normalized layer coordinates. |

## Notes
Center is normalized 0..1 (default [0.5,0.5]); radius is in pixels (default 100, range 0..2000). Adobe does not document numeric defaults; the quadratic falloff is a NinoCut choice giving the documented sharp-center/soft-edge behavior.