# Mirror

NinoCut MainFX effect com.themikudev.mainfx.mirror.

Reflects one side of an image across a line through Reflection Center (normalized vec2, default [0.5,0.5]) at Reflection Angle. At 0 deg the line is vertical and the left side is mirrored onto the right; at 90 deg the line is horizontal and the top is mirrored onto the bottom (matching the After Effects direction description). Pixels on the kept side sample the original; reflected pixels sample the reflected coordinate with bilinear clamped sampling. Premultiplied RGBA is mirrored; alpha mirrors with the image.

## After Effects reference
After Effects 27.0.1 -> Distort -> Mirror (catalog fx-native-mirror: Reflection Center, Reflection Angle). NinoCut exposes Reflection Center normalized 0..1 (AE uses pixels) and bounds angle to -360..360. Defaults [0.5,0.5] and 0 deg.

## Parameters
| Name | Type | Default | Range | Description |
| --- | --- | --- | --- | --- |
| reflection_center | vec2 | [0.5, 0.5] | any finite (normalized) | Point on reflection line. |
| reflection_angle | float | 0.0 | -360..360 (degrees) | Line orientation (0 = left onto right, 90 = top onto bottom). |
