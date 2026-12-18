# Gradient Ramp

NinoCut MainFX effect `com.themikudev.mainfx.gradient_ramp` (After Effects 27.0.1 Generate, catalog `fx-native-gradient-ramp`).

Start Of Ramp / End Of Ramp are normalized vec2 coordinates (0..1 = layer bounds). 
- **Linear Ramp**: `t = clamp(dot(p - start, end - start) / |end - start|^2, 0, 1)`.
- **Radial Ramp**: `t = clamp(|p - start| / |end - start|, 0, 1)`.
Color is a linear blend Start Color -> End Color at `t`. **Ramp Scatter** adds deterministic per-pixel hash dither with amplitude `scatter/100 * 0.5` to reduce banding (fixed seed plus frame for temporal dither). The ramp is premultiplied by the source alpha and mixed with the source by Blend With Original (0 = ramp, 100 = original).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| start_of_ramp | vec2 | [0.5,0] | normalized vec2 (0..1 = layer) | Start point in normalized layer coordinates (0..1). |
| start_color | color | "#000000" | color | Start Color |
| end_of_ramp | vec2 | [0.5,1] | normalized vec2 (0..1 = layer) | End point in normalized layer coordinates (0..1). |
| end_color | color | "#ffffff" | color | End Color |
| ramp_shape | enum | "Linear Ramp" | Linear Ramp, Radial Ramp | Ramp Shape |
| ramp_scatter | float | 0 | 0..100 (percent) | Adds deterministic dither noise to reduce banding. |
| blend_with_original | float | 0 | 0..100 (percent) | Blend With Original |

## Notes
Adobe's Generate page names only Start/End Of Ramp and Ramp Scatter and does not publish numeric defaults; NinoCut exposes the full standard Gradient Ramp controls (Start/End Color, Ramp Shape, Blend With Original) with documented defaults.