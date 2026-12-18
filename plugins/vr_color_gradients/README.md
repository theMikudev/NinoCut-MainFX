# VR Color Gradients

NinoCut MainFX effect `com.themikudev.mainfx.vr_color_gradients` — After Effects 27.0.1 Immersive Video **VR Color Gradients** (spherical distance-weighted color gradient overlay).

## Function

Overlays a configurable number of colored gradient points (up to four color/POI pairs selected by Points Number) on VR footage. Each point has its own color and normalized Point of Interest on the sphere; Gradient Power shapes the angular falloff, Gradient Blend feathers/merges the colors where points overlap, Opacity fades the gradient layer, and Blending Mode composites it over the source (Normal default). In After Effects the effect is a GPU (OpenCL) effect; this NinoCut plugin is a deterministic WASM shader.

## Spherical model (NinoCut)

These VR plugins mirror the controls of the Adobe After Effects 27.0.1 Immersive Video effects, whose internal GPU math is undocumented; the formulas below are NinoCut definitions and are shared by the whole VR batch:

- **Frame Layout** splits the output frame into eye views. `Monoscopic`: one view spanning the whole frame. `Stereoscopic Over/Under`: left eye = top half, right eye = bottom half. `Stereoscopic Side-by-Side`: left eye = left half, right eye = right half. Every eye is processed independently at half-frame resolution on its own source half; stereo halves never bleed into each other.
- **Eye UV**: for pixel (x, y) inside an eye view of size (eyeW, eyeH) with origin (offX, offY), local pixel (lx, ly) = (x - offX, y - offY) and `u = (lx + 0.5) / eyeW`, `v = (ly + 0.5) / eyeH`.
- **Angles**: `lon = (u - 0.5) * radians(HFOV)`, `lat = (0.5 - v) * radians(VFOV)`. Defaults HFOV = 360 degrees, VFOV = 180 degrees (full equirectangular). For VR 180 content set both to 180.
- **Sphere direction** (Y up, +Z forward, right-handed): `d = (cos(lat) * sin(lon), sin(lat), cos(lat) * cos(lon))`. Center of the eye (u = 0.5, v = 0.5) looks along +Z.
- **Inverse mapping**: `lon2 = atan2(dx, dz)`, `lat2 = asin(clamp(dy, -1, 1))`, `u2 = lon2 / radians(HFOV) + 0.5`, `v2 = 0.5 - lat2 / radians(VFOV)`.
- **Sampling**: source is sampled bilinear (premultiplied RGBA8) at absolute continuous pixel coordinates `(offX + clamp(u2 * eyeW - 0.5, 0, eyeW - 1), offY + clamp(v2 * eyeH - 0.5, 0, eyeH - 1))`. Longitude `u2` repeats/wraps via floor modulo (`mod(u2, 1)`); latitude `v2` clamps to 0..1. With zero rotation and 360x180 FOV the mapping is pixel-exact identity (each output pixel samples the same input pixel).
- **Caps and approximations**: all effects are closed-form, deterministic per pixel/frame, use no extra inputs, no passes and no buffers, output premultiplied `rgba8` at source dimensions, and stay well inside the 200M/frame fuel budget (a handful of trig/noise calls and at most 4 bilinear taps per pixel). Adobe renders these effects on the GPU at 8/16/32 bpc; NinoCut computes in f32 and outputs RGBA8.

### Gradient formulas (NinoCut definition)

- **Point directions**: each active point position `[px, py]` is converted with the same FOV mapping: `lon_i = (px - 0.5) * radians(HFOV)`, `lat_i = (0.5 - py) * radians(VFOV)`.
- **Spherical distance**: `cos(theta_i) = sin(lat) sin(lat_i) + cos(lat) cos(lat_i) cos(lon - lon_i)`, `theta_i = acos(clamp(cos(theta_i), -1, 1))` (great-circle angle in radians).
- **Raw influence**: `r_i = pow(max(0, 1 - theta_i / (pi/2)), GradientPower)` for active points `i <= Points Number`, else 0. Each point therefore covers a 90-degree spherical cap, full strength at its POI, fading to zero at 90 degrees; higher Gradient Power concentrates the color nearer the point.
- **Color blending**: `e = 6 - 5 * (GradientBlend / 100)`; blended color `C = sum(r_i^e * Color_i) / sum(r_i^e)`. At Gradient Blend 0 (e = 6) colors form sharp, nearest-point regions; at 100 (e = 1) they form a smooth weighted average. Higher values blend colors more and feather transitions inward.
- **Coverage / opacity**: gradient layer alpha `ga = clamp(sum(r_i), 0, 1) * Opacity / 100`. The raw sum makes the layer fade to transparent at cap edges and saturate to opaque where points overlap.
- **Compositing**: with premultiplied source `(sr, sg, sb, sa)` and straight gradient color `C`, `B(base, C)` is the selected blend mode (Normal = C, Add, Screen, Multiply, Overlay, Darken, Lighten), and `ao = ga + sa * (1 - ga)`; output `rgb = C * ga * (1 - sa) + srgb * (1 - ga) + ga * sa * B(base, C)`. At `sa = 1` this is the classic `mix(base, B(base, C), ga)`; at `ga = 0` or `Opacity = 0` the source is unchanged and pixel-exact.
- **Caps**: Points Number 1..4 (four color/vec2 pairs exposed); Gradient Power 0.05..8; Gradient Blend 0..100; per-pixel cost is up to 4 dot products/trig evaluations, no source taps beyond the original pixel.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | Frame layout of the VR footage: Monoscopic (one view), Stereoscopic Over/Under (left eye top half, right eye bottom half) or Stereoscopic Side-by-Side (left eye left half, right eye right half). Each eye is processed independently. |
| points_number | int | 2 | 1..4 | Number of active color points (1..4). Points above this count are ignored. |
| gradient_power | float | 1 | 0.05..8 (exponent) | Falloff exponent applied to every point influence w = (1 - angle / 90deg)^power. Higher values concentrate each color tightly around its point; lower values spread it broadly. |
| gradient_blend | float | 50 | 0..100 (percent) | How strongly colors blend where points overlap. 0 = sharp nearest-point color regions (exponent 6); 100 = smooth weighted color mixture (exponent 1). Higher values feather the transitions inward. |
| point_1_color | color | "#ff5a36" | color | Color of gradient point 1 (RGB; alpha ignored). |
| point_1_position | vec2 | [0.28,0.42] | normalized vec2 (0..1 = layer) | Point of Interest 1 in normalized eye-local UV (0..1). Maps to spherical longitude/latitude using the current FOV. |
| point_2_color | color | "#2f7bff" | color | Color of gradient point 2. |
| point_2_position | vec2 | [0.72,0.58] | normalized vec2 (0..1 = layer) | Point of Interest 2 in normalized eye-local UV. |
| point_3_color | color | "#39d98a" | color | Color of gradient point 3. |
| point_3_position | vec2 | [0.5,0.82] | normalized vec2 (0..1 = layer) | Point of Interest 3 in normalized eye-local UV. |
| point_4_color | color | "#ff4fd8" | color | Color of gradient point 4. |
| point_4_position | vec2 | [0.82,0.22] | normalized vec2 (0..1 = layer) | Point of Interest 4 in normalized eye-local UV. |
| opacity | float | 100 | 0..100 (percent) | Opacity of the gradient overlay layer: 100 = fully opaque inside covered regions, 0 = transparent (source unchanged). |
| blending_mode | enum | "Normal" | Normal, Add, Screen, Multiply, Overlay, Darken, Lighten | Blend mode used to composite the gradient color over the source footage (default Normal). |
| horizontal_fov | float | 360 | 30..360 (degrees) | Horizontal angular extent of the equirectangular frame. 360 = full sphere; set to 180 (with Vertical Field of View 180) for VR 180 footage. |
| vertical_fov | float | 180 | 30..180 (degrees) | Vertical angular extent of the equirectangular frame. 180 = pole to pole; set to 180 for VR 180 footage. |

## Presets

- `warm_cool` — Default two-point warm/cool gradient blended over the footage.
- `aurora_screen` — Three-point aurora gradient screened over the footage.
- `neon_quad_add` — Four neon points added at 70% opacity with strong concentration.
- `hard_regions` — Two points with sharp, barely blended color regions.
- `soft_multiply` — Broad, heavily blended two-point gradient multiplied over the footage.
- `stereo_sbs_vr180` — VR 180 Side-by-Side stereo layout with two screened points.
- `over_under_overlay` — Over/Under stereo layout with three points overlaid at 70%.

## Notes and approximations

- Adobe documents the controls (Points Number, Gradient Power, Gradient Blend, per-point color/POI, Opacity, Blending Mode default Normal, layout and FOV) but not the internal gradient math. NinoCut uses great-circle caps of 90 degrees, an exponent for Gradient Power, an exponent remap from 6 to 1 for Gradient Blend, and straight-color blend modes composited with premultiplied source-over.
- Points beyond Points Number are ignored. Points 1-4 are always declared so their colors and keyframeable POIs can be pre-set and animated.
- Point colors use the RGB part of the color parameter (alpha ignored); layer coverage is controlled by Opacity.
- Output is premultiplied RGBA8 at source dimensions; in stereo layouts both eyes evaluate the same normalized gradient in their own eye view.
