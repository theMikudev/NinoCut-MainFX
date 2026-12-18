# Polar Coordinates

NinoCut MainFX effect `com.themikudev.mainfx.polar_coordinates` (After Effects 27.0.1 Distort, catalog `fx-native-polar-coordinates`).

Let center `c = (width/2, height/2)` and `maxR = max(0.5 * min(width, height), 1)`.
- **Rect To Polar**: for output pixel `(x,y)`: `r = hypot(x-cx, y-cy)/maxR`, `theta = atan2(y-cy, x-cx)`; sample source at `sx = (theta/(2π)+0.5)*width`, `sy = r*height`. Horizontal lines in the source become circles and vertical lines become radial lines.
- **Polar To Rect**: for output pixel `(x,y)`: `theta = (x/width-0.5)*2π`, `r = (y/height)*maxR`; sample source at `(cx + r cos theta, cy + r sin theta)`.

**Interpolation** (0..100%, default 100) linearly blends the sample coordinates between the original pixel and the converted coordinates. Samples use bilinear filtering with clamped addressing on premultiplied RGBA.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| interpolation | float | 100 | 0..100 (percent) | 0% = no distortion, 100% = full conversion. |
| type_of_conversion | enum | "Rect To Polar" | Rect To Polar, Polar To Rect | Type of Conversion |
