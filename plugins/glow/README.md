# Glow

NinoCut MainFX effect `com.themikudev.mainfx.glow` (After Effects 27.0.1 Stylize, catalog `fx-native-glow`).

1. **Glow source** (rgba32f `glow_prep`): with Glow Based On **Color**, `f = clamp((luma - threshold/100) / max(1 - threshold/100, 0.001), 0, 1)`; with **Alpha**, `f = alpha`. Glow color = straight RGB * f.
2. **Blur**: separable 5-tap Gaussian passes `glow_h` then `glow_v` with sigma = Glow Radius / 2 (radius 0..100 px), sampled at offsets -2*sigma..+2*sigma with normalized Gaussian weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353]. Glow Dimensions can limit to Horizontal or Vertical. Samples outside the frame contribute zero (weight retained).
3. **Intensity**: glow RGB *= Glow Intensity (0..5).
4. **Glow Colors**: **Original Colors** keeps blurred RGB. **A & B Colors** computes `cycle = max(glowRGB) * color_loops + color_phase/360`; loops via Sawtooth (`mod`), Triangle (ping-pong) or Sine; A & B Midpoint bends the 0..1 gradient mapping (0.5 = linear); then Color A -> Color B is chosen and multiplied by `max(glowRGB) * intensity`.
5. **Composite Original**:
   - **On Top**: glow is composited over the original using **Glow Operation** (Screen, Add, Lighten, Overlay, Soft Light, Multiply, Normal); alpha becomes union `a + ga*(1-a)`.
   - **Behind**: original over glow (`rgb + glow*(1-a)`).
   - **None**: glow only (premultiplied by glow alpha).
RGB is clamped to the resulting alpha.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| glow_based_on | enum | "Color" | Color, Alpha | Glow Based On |
| glow_threshold | float | 60 | 0..100 (percent) | Percentage brightness below which pixels do not glow (Color mode). |
| glow_radius | float | 25 | 0..100 (pixels (blur sigma = radius/2)) | Glow Radius |
| glow_intensity | float | 1 | 0..5 | Glow Intensity |
| composite_original | enum | "On Top" | On Top, Behind, None | Composite Original |
| glow_operation | enum | "Screen" | Screen, Add, Lighten, Overlay, Soft Light, Multiply, Normal | Glow Operation |
| glow_colors | enum | "Original Colors" | Original Colors, A & B Colors | Glow Colors |
| color_a | color | "#ffffff" | color | Color A |
| color_b | color | "#3366ff" | color | Color B |
| color_looping | enum | "Sawtooth" | Sawtooth, Triangle, Sine | Color Looping |
| color_loops | float | 1 | 0.1..8 | Color Loops |
| color_phase | float | 0 | -360..360 (degrees) | Color Phase |
| midpoint | float | 0.5 | 0..1 | A & B Midpoint |
| glow_dimensions | enum | "Horizontal and Vertical" | Horizontal and Vertical, Horizontal, Vertical | Glow Dimensions |

## Notes
Adobe's page names Glow Based On, Threshold, Radius, Intensity, Composite Original, Glow Operation, Glow Colors, Color Looping/Loops/Phase, A & B Midpoint, Color A/B and Glow Dimensions but does not enumerate every operation/looping option or numeric defaults. NinoCut implements the listed 7 operations and 3 looping shapes with documented formulas and defaults; arbitrary-map glow colors are not included. Glow Radius capped at 100 px for bounded sampling.