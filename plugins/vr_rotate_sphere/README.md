# VR Rotate Sphere

NinoCut MainFX effect `com.themikudev.mainfx.vr_rotate_sphere` — After Effects 27.0.1 Immersive Video **VR Rotate Sphere** (re-orient equirectangular VR footage with Tilt/Pan/Roll).

## Function

Rotates the spherical view of VR footage with **Tilt (X axis)**, **Pan (Y axis)** and **Roll (Z axis)** to readjust the focal point, straighten the horizon and add camera moves. **Invert Rotation** negates all three angles. Shared **Frame Layout** and **Horizontal/Vertical Field of View** controls support monoscopic, stereo Over/Under and Side-by-Side footage and VR 180 (FOV 180x180; default 360x180). After Effects renders this as a GPU (OpenCL) effect; this NinoCut plugin is a deterministic closed-form WASM shader.

## Spherical model (NinoCut)

These VR plugins mirror the controls of the Adobe After Effects 27.0.1 Immersive Video effects, whose internal GPU math is undocumented; the formulas below are NinoCut definitions and are shared by the whole VR batch:

- **Frame Layout** splits the output frame into eye views. `Monoscopic`: one view spanning the whole frame. `Stereoscopic Over/Under`: left eye = top half, right eye = bottom half. `Stereoscopic Side-by-Side`: left eye = left half, right eye = right half. Every eye is processed independently at half-frame resolution on its own source half; stereo halves never bleed into each other.
- **Eye UV**: for pixel (x, y) inside an eye view of size (eyeW, eyeH) with origin (offX, offY), local pixel (lx, ly) = (x - offX, y - offY) and `u = (lx + 0.5) / eyeW`, `v = (ly + 0.5) / eyeH`.
- **Angles**: `lon = (u - 0.5) * radians(HFOV)`, `lat = (0.5 - v) * radians(VFOV)`. Defaults HFOV = 360 degrees, VFOV = 180 degrees (full equirectangular). For VR 180 content set both to 180.
- **Sphere direction** (Y up, +Z forward, right-handed): `d = (cos(lat) * sin(lon), sin(lat), cos(lat) * cos(lon))`. Center of the eye (u = 0.5, v = 0.5) looks along +Z.
- **Inverse mapping**: `lon2 = atan2(dx, dz)`, `lat2 = asin(clamp(dy, -1, 1))`, `u2 = lon2 / radians(HFOV) + 0.5`, `v2 = 0.5 - lat2 / radians(VFOV)`.
- **Sampling**: source is sampled bilinear (premultiplied RGBA8) at absolute continuous pixel coordinates `(offX + clamp(u2 * eyeW - 0.5, 0, eyeW - 1), offY + clamp(v2 * eyeH - 0.5, 0, eyeH - 1))`. Longitude `u2` repeats/wraps via floor modulo (`mod(u2, 1)`); latitude `v2` clamps to 0..1. With zero rotation and 360x180 FOV the mapping is pixel-exact identity (each output pixel samples the same input pixel).
- **Caps and approximations**: all effects are closed-form, deterministic per pixel/frame, use no extra inputs, no passes and no buffers, output premultiplied `rgba8` at source dimensions, and stay well inside the 200M/frame fuel budget (a handful of trig/noise calls and at most 4 bilinear taps per pixel). Adobe renders these effects on the GPU at 8/16/32 bpc; NinoCut computes in f32 and outputs RGBA8.

### Rotation formulas (NinoCut definition)

- **Output eye ray**: direction `d = (cos(lat) sin(lon), sin(lat), cos(lat) cos(lon))` from eye UV and FOV (Y up, +Z forward, right-handed).
- **Angles**: `pan = radians(Pan Y) * s`, `tilt = radians(Tilt X) * s`, `roll = radians(Roll Z) * s`, with `s = -1` when Invert Rotation is on, otherwise `+1`. Angles are wrapped by trig (manifest range +-180 degrees).
- **Content rotation**: the sphere content is rotated by `R = Ry(pan) * Rx(tilt) * Rz(roll)` (roll in the image plane first, then tilt about X, then pan about Y). Right-handed standard matrices with Y up / +Z forward:
  - `Ry(a): (x cos a + z sin a, y, -x sin a + z cos a)`
  - `Rx(a): (x, y cos a - z sin a, y sin a + z cos a)`
  - `Rz(a): (x cos a - y sin a, x sin a + y cos a, z)`
- **Inverse sampling**: the output pixel at ray `d` samples the source that moved there, i.e. direction `d' = R^T * d`:
  1. `x1 = dx cos(pan) - dz sin(pan)`, `y1 = dy`, `z1 = dx sin(pan) + dz cos(pan)` (inverse pan)
  2. `x2 = x1`, `y2 = y1 cos(tilt) + z1 sin(tilt)`, `z2 = -y1 sin(tilt) + z1 cos(tilt)` (inverse tilt)
  3. `x3 = x2 cos(roll) + y2 sin(roll)`, `y3 = -x2 sin(roll) + y2 cos(roll)`, `z3 = z2` (inverse roll)
- **Back to source UV**: `lon2 = atan2(x3, z3)`, `lat2 = asin(clamp(y3, -1, 1))`, `u2 = mod(lon2 / radians(HFOV) + 0.5, 1)` (longitude repeats), `v2 = clamp(0.5 - lat2 / radians(VFOV), 0, 1)` (latitude clamps at the poles). The source is sampled bilinearly inside the same eye half at `(offX + clamp(u2 eyeW - 0.5, 0, eyeW-1), offY + clamp(v2 eyeH - 0.5, 0, eyeH-1))`.
- **Direction of motion**: positive Pan turns the sphere to the right (content shifts right, camera pans left); positive Tilt brings content from above into view (scene tilts downward); positive Roll rotates the content counterclockwise about the forward axis. Invert Rotation reverses all three.
- **Identity**: Tilt = Pan = Roll = 0 (or zero after invert) and 360x180 FOV reproduces every source pixel exactly; with stereo layouts each eye is rotated identically in its own half.
- **Cost**: closed form, no loops/noise, 1 bilinear source tap per pixel (4 channel samples at the same coordinate).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frame_layout | enum | "Monoscopic" | Monoscopic, Stereoscopic Over/Under, Stereoscopic Side-by-Side | Frame layout of the VR footage: Monoscopic (one view), Stereoscopic Over/Under (left eye top half, right eye bottom half) or Stereoscopic Side-by-Side (left eye left half, right eye right half). Each eye is processed independently. |
| invert_rotation | bool | false | bool | Inverts the Tilt, Pan and Roll angles (negates all three), matching After Effects Invert Rotation. |
| tilt_x | float | 0 | -180..180 (degrees) | Rotation around the X axis applied to the sphere content. Positive values bring content from above into view (the scene tilts downward). |
| pan_y | float | 0 | -180..180 (degrees) | Rotation around the Y axis applied to the sphere content. Positive values turn the sphere to the right (content moves right, view pans left). |
| roll_z | float | 0 | -180..180 (degrees) | Rotation around the Z (forward) axis applied to the sphere content: straightens or tilts the horizon. |
| horizontal_fov | float | 360 | 30..360 (degrees) | Horizontal angular extent of the equirectangular frame. 360 = full sphere; set to 180 (with Vertical Field of View 180) for VR 180 footage. |
| vertical_fov | float | 180 | 30..180 (degrees) | Vertical angular extent of the equirectangular frame. 180 = pole to pole; set to 180 for VR 180 footage. |

## Presets

- `pan_45` — Turn the sphere 45 degrees around Y.
- `tilt_25` — Tilt the sphere 25 degrees around X.
- `roll_30` — Roll the horizon 30 degrees around Z.
- `invert_pan_45` — Pan 45 degrees with Invert Rotation enabled (turns the opposite way).
- `stereo_sbs_pan_40` — Side-by-Side stereo layout panned 40 degrees right and tilted 10 degrees.
- `stereo_ou_roll_15` — Over/Under stereo layout panned -20 degrees and rolled 15 degrees.
- `vr180_pan_30` — VR 180 FOV (180x180) panned 30 degrees right.
- `polar_tilt_90` — Tilt 90 degrees to look straight at the polar region (latitude clamp at the pole).

## Notes and approximations

- Adobe documents only the qualitative behavior (Tilt/Pan/Roll readjust focal point, straighten horizon, add camera movements; Invert Rotation inverts them; FOV default 360x180 and 180x180 for VR180) — the exact Euler order and sign conventions are undocumented. NinoCut uses the explicit right-handed `Ry(pan) Rx(tilt) Rz(roll)` content rotation and its transpose for sampling as written above.
- With FOV below 360 (e.g. VR 180), rotating can look up directions outside the original lens; the inverse UV wraps longitude by floor modulo (per the shared spherical helper model) so the source repeats horizontally instead of turning black.
- Bilinear sampling clamps within the eye half, so stereo halves never bleed; at the poles latitude clamps to the border row.
- Output is premultiplied RGBA8 at source dimensions. No passes, buffers, inputs or GPU requirement beyond NinoCut's WASM sandbox; fuel usage is tiny relative to the 200M/frame budget.
