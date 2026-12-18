# VR Chromatic Aberrations

NinoCut MainFX effect `com.themikudev.mainfx.vr_chromatic_aberrations` — After Effects 27.0.1 Immersive Video **VR Chromatic Aberrations** (spherically aware radial RGB fringing).

## Function

Scales the Red, Green and Blue channels radially around a movable **Point of Interest** with separate scales per channel and a falloff mask from the POI, on Monoscopic or Stereoscopic VR footage. In After Effects the effect is a GPU (OpenCL) effect; this NinoCut plugin is a deterministic WASM shader with identical documented controls.

## Spherical model (NinoCut)

These VR plugins mirror the controls of the Adobe After Effects 27.0.1 Immersive Video effects, whose internal GPU math is undocumented; the formulas below are NinoCut definitions and are shared by the whole VR batch:

- **Frame Layout** splits the output frame into eye views. `Monoscopic`: one view spanning the whole frame. `Stereoscopic Over/Under`: left eye = top half, right eye = bottom half. `Stereoscopic Side-by-Side`: left eye = left half, right eye = right half. Every eye is processed independently at half-frame resolution on its own source half; stereo halves never bleed into each other.
- **Eye UV**: for pixel (x, y) inside an eye view of size (eyeW, eyeH) with origin (offX, offY), local pixel (lx, ly) = (x - offX, y - offY) and `u = (lx + 0.5) / eyeW`, `v = (ly + 0.5) / eyeH`.
- **Angles**: `lon = (u - 0.5) * radians(HFOV)`, `lat = (0.5 - v) * radians(VFOV)`. Defaults HFOV = 360 degrees, VFOV = 180 degrees (full equirectangular). For VR 180 content set both to 180.
- **Sphere direction** (Y up, +Z forward, right-handed): `d = (cos(lat) * sin(lon), sin(lat), cos(lat) * cos(lon))`. Center of the eye (u = 0.5, v = 0.5) looks along +Z.
- **Inverse mapping**: `lon2 = atan2(dx, dz)`, `lat2 = asin(clamp(dy, -1, 1))`, `u2 = lon2 / radians(HFOV) + 0.5`, `v2 = 0.5 - lat2 / radians(VFOV)`.
- **Sampling**: source is sampled bilinear (premultiplied RGBA8) at absolute continuous pixel coordinates `(offX + clamp(u2 * eyeW - 0.5, 0, eyeW - 1), offY + clamp(v2 * eyeH - 0.5, 0, eyeH - 1))`. Longitude `u2` repeats/wraps via floor modulo (`mod(u2, 1)`); latitude `v2` clamps to 0..1. With zero rotation and 360x180 FOV the mapping is pixel-exact identity (each output pixel samples the same input pixel).
- **Caps and approximations**: all effects are closed-form, deterministic per pixel/frame, use no extra inputs, no passes and no buffers, output premultiplied `rgba8` at source dimensions, and stay well inside the 200M/frame fuel budget (a handful of trig/noise calls and at most 4 bilinear taps per pixel). Adobe renders these effects on the GPU at 8/16/32 bpc; NinoCut computes in f32 and outputs RGBA8.

### Aberration formulas (NinoCut definition)

- **POI**: `point_of_interest` is a vec2 in normalized **eye-local** UV (0..1; default [0.5, 0.5]). In stereo layouts each eye uses its own copy of the normalized POI.
- **Falloff distance**: aspect-corrected distance `d = hypot((u - poix) * (eyeW / eyeH), v - poiy)` in eye-height units; `w = smoothstep(0, 1, clamp(d / FalloffDistance, 0, 1))` (`FalloffDistance = 0` gives `w = 1`). With **Falloff Invert** on, `w = 1 - w`: full aberration at the POI fading to none at the falloff distance.
- **Channel scaling**: `s_c = mix(1, Aberration_c, w)`; the channel samples the equirectangular source at `uv_c = POI + (uv - POI) / s_c`. Scales above 1 magnify that channel about the POI, scales below 1 shrink it. `uv_c.x` wraps in longitude via floor modulo, `uv_c.y` clamps in latitude, then the coordinate is bilinearly sampled inside the same eye half.
- **Identity**: `Aberration Red = Green = Blue = 1` (or `w = 0`) reproduces the source pixel-exactly.
- **Alpha**: the output alpha is taken from the Green channel sample; RGB are sampled independently (3 bilinear taps, alpha reuses the green tap).
- **FOV**: `horizontal_fov` (30..360, default 360) and `vertical_fov` (30..180, default 180) are shared VR controls. Because the effect scales in eye-local equirectangular UV around the POI and the spherical mapping is identity, the FOV cancels out of the pixel coordinate math for this effect; it is kept for AE control parity and documents the footage lens.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | Frame layout of the VR footage: Monoscopic (one view), Stereoscopic Over/Under (left eye top half, right eye bottom half) or Stereoscopic Side-by-Side (left eye left half, right eye right half). Each eye is processed independently. |
| point_of_interest | vec2 | [0.5,0.5] | normalized vec2 (0..1 = layer) | Center of the radial channel scaling in normalized eye-local UV (0..1 = eye view; [0.5,0.5] = eye center). Keyframeable to move the center of the fringing. |
| aberration_red | float | 1 | 0.5..2 (x) | Radial scale of the Red channel around the Point of Interest. 1.0 = unchanged; values above 1 magnify red, below 1 shrink it toward the POI. |
| aberration_green | float | 1 | 0.5..2 (x) | Radial scale of the Green channel around the Point of Interest (1.0 = unchanged). Also supplies the alpha channel of the result. |
| aberration_blue | float | 1 | 0.5..2 (x) | Radial scale of the Blue channel around the Point of Interest (1.0 = unchanged). |
| falloff_distance | float | 0.6 | 0..4 (eye heights) | Distance from the Point of Interest over which channel scaling fades in, measured in eye-height units (aspect-corrected). Larger values spread the fade over a wider region so fringing stays visible farther out; 0 applies the aberration uniformly everywhere. |
| falloff_invert | bool | false | bool | Inverts the falloff mask: full aberration at the Point of Interest fading to no aberration beyond Falloff Distance, restricting aberrations around the POI. |
| horizontal_fov | float | 360 | 30..360 (degrees) | Horizontal angular extent of the equirectangular frame. 360 = full sphere; set to 180 (with Vertical Field of View 180) for VR 180 footage. |
| vertical_fov | float | 180 | 30..180 (degrees) | Vertical angular extent of the equirectangular frame. 180 = pole to pole; set to 180 for VR 180 footage. |

## Presets

- `subtle` — Gentle red/blue lens-style fringing that builds outward from the eye center.
- `strong_fringe` — Wide red/blue split with full fringing across most of the sphere.
- `inverted_center` — Strong fringing concentrated around the Point of Interest and fading out with distance.
- `off_center_poi` — POI moved to the upper-left quadrant so fringing radiates from off-center.
- `stereo_sbs` — Mild fringing in Stereoscopic Side-by-Side layout.
- `vr180_over_under` — VR 180 (FOV 180x180) in Stereoscopic Over/Under with classic red/blue fringing.

## Notes and approximations

- Adobe documents only that each channel has a scale, that the POI can be keyframed, and that Falloff Distance/Invert shape fringing around the POI; exact AE formulas and defaults are undocumented. NinoCut defines the radial UV scaling and smoothstep falloff above.
- Falloff Distance is expressed in eye heights (0..4, default 0.6). Larger values spread the fade-in over a wider region so fringing stays visible farther from the POI, matching the documented "higher = more clear aberrations"; 0 gives uniform fringing.
- Scaling is linear in equirectangular angular coordinates (not a 3D rotation about the POI), so fringing stretches slightly near the poles, as with typical lens-aberration approximations.
- Output is premultiplied RGBA8 at source dimensions; fuel cost is a few trig calls and at most 3 bilinear source taps per pixel.
