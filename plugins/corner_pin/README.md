# Corner Pin

NinoCut MainFX effect `com.themikudev.mainfx.corner_pin` (After Effects 27.0.1 Distort, catalog `fx-native-corner-pin`).

Each pin is a normalized vec2 output coordinate (0..1 = layer bounds) specifying where the corresponding source corner lands. Defaults are identity: Upper Left (0,0), Upper Right (1,0), Lower Left (0,1), Lower Right (1,1). For each output pixel (normalized p), the shader solves the bilinear equation

`p = (1-u)(1-v) UL + u(1-v) UR + (1-u)v LL + uv LR`

for source coordinates (u,v) using 8 Newton iterations (singular Jacobian keeps the current estimate). If u,v are inside 0..1 the source is sampled bilinearly at `(u*(width-1), v*(height-1))`; outside the pin quad output is transparent. Premultiplied RGBA/alpha are mapped together.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| upper_left | vec2 | [0,0] | normalized vec2 (0..1 = layer) | Output position (normalized 0..1) of the source upper-left corner. |
| upper_right | vec2 | [1,0] | normalized vec2 (0..1 = layer) | Output position of the source upper-right corner. |
| lower_left | vec2 | [0,1] | normalized vec2 (0..1 = layer) | Output position of the source lower-left corner. |
| lower_right | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Output position of the source lower-right corner. |

## Notes
After Effects displays corner pins in layer pixel coordinates and supports dragging pins in the Composition panel; NinoCut exposes them as normalized vec2 parameters (animateable/keyframeable). Also note Adobe's page does not describe alpha handling; transparent outside-quad output is a NinoCut choice.