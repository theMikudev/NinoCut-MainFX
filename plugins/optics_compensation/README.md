# Optics Compensation

NinoCut MainFX effect `com.themikudev.mainfx.optics_compensation` (After Effects 27.0.1 Distort, catalog `fx-native-optics-compensation`).

Optics Compensation adds or removes camera lens distortion around a configurable View Center: with **Reverse Lens Distortion** off it adds barrel (wide-angle/fisheye) distortion; with Reverse on it removes barrel distortion (pincushion correction) and stretches the image outward. The effect outputs `rgba8` at the source dimensions and samples the premultiplied source bilinearly.

## Formula (explicit NinoCut definition)
Adobe documents the controls and qualitative behavior (FOV relative to the layer and orientation, Reverse removes distortion, Optimal Pixels keeps pixel information, Resize is enabled by Reverse) but not the internal lens polynomial. NinoCut uses a perspective/equidistant ray model:

1. **View scale**: View Center is `(cx, cy) = (view_center.x * width, view_center.y * height)`. The orientation half-extent `h` is `width/2` (Horizontal), `height/2` (Vertical), or `hypot(width, height)/2` (Diagonal). So normalized radius 1 is the layer edge along the chosen orientation axis (the corner for Diagonal).
2. **Angles**: `A = radians(FOV)/2`, `T = tan(A)`. FOV is clamped to 0..150 degrees; `FOV = 0` is exact identity.
3. **Normalized offset**: `(u, v) = zoom * ((x - cx)/h, (y - cy)/h)`, radial distance `r = hypot(u, v)`.
4. **Radial remap**:
   - **Reverse off (adds barrel)**: `r_src = tan(min(r * A, 1.5533)) / T`. The rectilinear source radius `r_src` maps to output radius `atan(r_src * T) / A`, which magnifies the center and compresses outer pixels (barrel bulge). Horizontal radius 1 stays fixed. `r * A` is capped at 1.5533 rad (about 89 degrees) for bounded sampling.
   - **Reverse on (removes barrel)**: `r_src = atan(r * T) / A`, the exact inverse map for `zoom = 1`. Magnification decreases inward and increases outward: content stretches beyond the frame.
   - `r_src` is capped at 64 normalized units.
5. **Source coordinate**: `sx = cx + u * (r_src / r) * h`, `sy = cy + v * (r_src / r) * h` (direction preserved; at `r = 0` the scale is 1). The premultiplied source is sampled bilinearly with clamped edges when `(sx, sy)` lies inside the pixel-center range `[0, width-1] x [0, height-1]`; samples falling outside the source frame are transparent (premultiplied 0,0,0,0), matching After Effects layer bounds.
6. **Optimal Pixels** (bool): computes `rc`, the normalized distance from View Center to the farthest frame corner, and applies an automatic zoom factor that maps that corner to the matching source corner radius `rc`:
   - Reverse off: `z_opt = atan(rc * T) / (rc * A)` (slightly less than 1, zooming in so no source pixels are wasted on out-of-frame samples).
   - Reverse on: `z_opt = tan(min(rc * A, 1.5533)) / (rc * T)` (greater than or equal to 1, zooming out to fit the stretched layer).
   Because `z_opt` depends on FOV, turning Optimal Pixels on changes the mapping for every FOV (> 0), matching Adobe's note that FOV values are no longer reversible once it is selected.
7. **Resize** (only active when Reverse is on): the full-stretch factor is `S = tan(min(rc * A, 1.5533)) / (rc * T)` (clamped to 1..16). Off: `z_res = 1`; Max 2X: `min(2, S)`; Max 4X: `min(4, S)`; Unlimited: `S`; `Resize` is ignored when Reverse is off, matching Adobe's rule that Resize is only usable with Reverse Lens Distortion. Total zoom is `zoom = clamp(z_opt * z_res, 0.05, 16)`.
8. **Sampling**: bilinear, clamped inside the frame, premultiplied RGBA in and out; alpha is distorted with RGB.

### Resize limitation (fixed-frame interpretation)
In After Effects, Resize enlarges the **layer bounds/canvas** when Reverse Lens Distortion stretches pixels past the original layer size. NinoCut effect plugins must return an image with the source dimensions (`output.dimensions = "same"`), so the output canvas cannot grow. NinoCut therefore implements the closest size-preserving equivalent: Resize (and Optimal Pixels) **zoom the sampling coordinates out** by the stretch factor so the stretched result fits inside the unchanged output frame. No extra output pixels or resolution are created, and content stretched past the original frame is only visible to the extent the zoom-out brings it back in-frame. Max 2X / Max 4X cap that zoom-out at 2x / 4x of the original sampling scale; Unlimited uses the computed stretch `S` (bounded to 16x for the render budget). If Optimal Pixels and Resize are both enabled, their zoom factors multiply.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| field_of_view | float | 40 | 0..150 (degrees) | Field of view of the distorted footage along the FOV Orientation axis. Larger values increase distortion; 0 is identity. |
| reverse_lens_distortion | bool | false | bool | Off adds barrel (wide-angle/fisheye) distortion; on removes barrel distortion (pincushion correction) and enables Resize. |
| fov_orientation | enum | "Horizontal" | Horizontal, Vertical, Diagonal | Layer axis that spans the Field Of View: full width, full height, or full diagonal. |
| view_center | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Normalized optical center in layer coordinates (0..1 = layer; multiplied by layer width/height). |
| optimal_pixels | bool | false | bool | Scales sampling so the farthest frame corner maps to the matching source corner, maximizing retained pixel information. Like Adobe notes, FOV is no longer exactly reversible while on. |
| resize | enum | "Off" | Off, Max 2X, Max 4X, Unlimited | Only active with Reverse Lens Distortion. Fixed-frame NinoCut interpretation: zooms sampling out so stretched pixels fit the unchanged output frame (Off = 1x; Max 2X / Max 4X cap zoom-out at 2x / 4x; Unlimited fits the full stretch). |

Defaults are NinoCut choices: FOV 40 degrees (the value Adobe cites in its Reverse example), Reverse off, Horizontal, View Center [0.5, 0.5], Optimal Pixels off, Resize Off. Adobe does not publish numeric defaults or ranges.

## Presets
| Preset | Description |
| --- | --- |
| remove_wide_angle | Adobe documented example: remove wide-angle barrel distortion at FOV 40 with Reverse Lens Distortion and Max 2X resize. |
| clean_corners | Adds mild barrel distortion while Optimal Pixels keeps full-frame corner coverage. |
| fisheye_bulge | Strong wide-angle bulge centered in the layer with full pixel usage. |
| vertical_correct | Corrects barrel distortion measured along the vertical axis. |
| offcenter_unlimited | Off-center lens correction with unlimited zoom-out to fit the stretched layer. |

## Notes and limitations
- FOV is clamped to 0..150 degrees in the manifest; the shader additionally guards the tangent argument (89 degrees) and the radial scale for numerical safety.
- View Center is multiplied by width/height (the same normalized-center convention as Twirl), so [0.5, 0.5] is the layer midpoint.
- With Reverse off and Optimal Pixels off, strong FOV values can map frame corners outside the source, producing transparent corners. Reverse on at zoom 1 never samples outside the source frame.
- FOV is animatable and resamples smoothly; Reverse, Optimal Pixels and Resize change the mapping formula, so animate FOV for lens-breathing style moves.
- Single pass, 4 bilinear channel samples per pixel; no per-pixel loops.

## Build
`Build.exe --dir plugins\optics_compensation --check --json` then `Build.exe --dir plugins\optics_compensation --json`.
License MIT. Original NinoCut DSL v3 implementation.
