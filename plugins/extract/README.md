# Extract

NinoCut MainFX effect `com.themikudev.mainfx.extract` (After Effects 27.0.1 Keying, catalog `fx-native-extract`).

Selects a channel value `v` on a 0..255 scale (Luminance is Rec.709 of straight RGB; Red/Green/Blue are straight channel * 255; Alpha is alpha * 255). Pixels with `black_point <= v <= white_point` remain opaque; pixels outside are keyed out:
- Lower edge: 0 at `black_point - black_softness`, ramping linearly to 1 at `black_point`.
- Upper edge: 1 at `white_point`, ramping linearly to 0 at `white_point + white_softness`.
- Softness 0 gives a hard cut at the point.

`matte = lo_edge * hi_edge`, `out_alpha = source_alpha * matte`, RGB is premultiplied by out_alpha. Histogram display from After Effects is UI-only and not represented.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| channel | enum | "Luminance" | Luminance, Red, Green, Blue, Alpha | Channel |
| black_point | float | 0 | 0..255 (0-255) | Black Point |
| white_point | float | 255 | 0..255 (0-255) | White Point |
| black_softness | float | 0 | 0..255 (0-255) | Black Softness |
| white_softness | float | 0 | 0..255 (0-255) | White Softness |

## Notes
Defaults: Luminance, black 0, white 255, softness 0. If black_point > white_point the matte is empty.