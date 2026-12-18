# Fast Box Blur

NinoCut MainFX effect `com.themikudev.mainfx.fast_box_blur` (After Effects 27.0.1 Blur & Sharpen, catalog `fx-native-fast-box-blur`).

Implements Fast Box Blur as repeated separable box averaging over premultiplied RGBA. Each iteration runs a horizontal pass then a vertical pass (six rgba32f passes total, followed by the final shader); Iterations can be 1, 2 or 3. Blur Radius is 0..100 pixels (default 5). To stay inside the SDK fuel budget, the first iteration uses a 5-tap box average (offsets -radius, -radius/2, 0, +radius/2, +radius) per axis and iterations 2-3 use a 3-tap average (offsets -radius, 0, +radius) per axis; all taps use bilinear filtering.

Blur Dimensions limits passes to Horizontal or Vertical (other axis is copied). **Repeat Edge Pixels on** clamps out-of-frame samples to the edge; **off** treats outside samples as zero while retaining kernel weight, fading edges. Alpha is blurred together with RGB (premultiplied-correct). Output is clamped RGBA8.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_radius | float | 5 | 0..100 (pixels) | Blur Radius |
| iterations | int | 1 | 1..3 | Number of box blur iterations (1-3). |
| blur_dimensions | enum | "Horizontal and Vertical" | Horizontal and Vertical, Horizontal, Vertical | Blur Dimensions |
| repeat_edge_pixels | bool | true | bool | Repeat Edge Pixels |

## Notes
Adobe does not document numeric defaults for Fast Box Blur; NinoCut defaults are radius 5, 1 iteration, both dimensions, repeat edges on. Box-blur repetitions use the same radius each iteration.