# VR Sphere to Plane (native After Effects effect)

NinoCut MainFX effect `com.themikudev.mainfx.vr_sphere_to_plane` (catalog id `fx-native-vr-sphere-to-plane`) - clean-room remake of the After Effects 27.0.1 Immersive Video **VR Sphere to Plane** effect.

## Function

VR Sphere to Plane converts 360-degree spherical VR footage into a flat 2D view, extracting a specific view/angle from equirectangular footage. Documented After Effects controls implemented here: **Input Format** (format of the 360 footage), **Output Frame Width** (horizontal resolution of the flat frame; higher widths give a higher-resolution view), **Output Frame Ratio** (aspect ratio of the flat output; **Unchanged** keeps the ratio of the input/composition), and **Rotate Projection** with its three **Projection Tilt (Y-axis)** (left-right), **(X-axis)** (up-down) and **(Z-axis)** (around the center axis) sub-controls.

Adobe's effect renders on the GPU and its internal formulas and option lists are undocumented; everything below is a documented NinoCut clean-room definition. Unlike the other VR plugins, this effect uses **custom-sized output**: the source layer is sphere footage, and the output frame is the flat view at `Output Frame Width` x computed height, with bounds origin `(0, 0)`. The resized canvas can be much larger than the source (functionally growing the output bounds beyond the source layer, similar in spirit to Grow Bounds), and upscaled views use a detail-preserving resampler (inspired by Detail-preserving Upscale: clean sampling with edge/detail enhancement when enlarging, without adding ringing at downscale).

## Approximations and clean-room choices

- **Input Format options** (Adobe's list is undocumented): `Equirectangular 360` (default; monoscopic full 360x180 sphere, longitude wraps seamlessly), `VR 180` (monoscopic 180-degree horizontal FOV; directions outside the 180-degree front hemisphere output transparent), `Stereoscopic Over/Under` (left eye top half, right eye bottom half) and `Stereoscopic Side-by-Side` (left eye left half, right eye right half). For stereo inputs both source eyes are 360x180 equirectangular views, and the flat output keeps the same stereo layout (Over/Under or Side-by-Side), each eye rendered independently with the same view.
- **Fixed field of view**: no FOV control is documented for VR Sphere to Plane. The clean-room camera is a rectilinear (perspective) camera with a fixed **90-degree horizontal field of view**; vertical FOV follows from the eye output aspect ratio. For a 16:9 frame the vertical FOV is about 58.7 degrees.
- **Output Frame Ratio options** (only "Unchanged" is documented in public sources): `Unchanged` (default; height = width * source height / source width), `16:9`, `4:3`, `1:1`, `9:16`, `21:9` (height = width / ratio).
- **Output Frame Width** is an integer in 16..16384 px. Default 192 px is a clean-room fuel-safe default (Adobe defaults are undocumented). Computed height is clamped to 16384 px and to `floor(67,108,864 / width)` px so the RGBA8 output never exceeds the host 256 MiB output limit; at extreme widths/ratios the aspect ratio is capped accordingly. Independently, the host fuel budget of 200M per frame allows roughly 50,000 output pixels per call in the clean-room shader (measured ~3.8k fuel/px: 232x232 passes, 240x240 fails); larger widths are accepted syntactically but can fail with a fuel error on the host.
- **GPU / bit depth**: After Effects requires Mercury GPU Acceleration (OpenCL) and supports 8/16/32 bpc. NinoCut computes in f32 and returns RGBA8 premultiplied output; no GPU or higher bit-depth output is provided.

## Formulas (NinoCut clean-room definition)

All angles are radians unless noted. Source coordinates are premultiplied RGBA8; pixel centers are at integer coordinates.

1. **Layouts**: source eye sizes: mono = (W, H); Over/Under = (W, H/2) with offsets (0, 0) left and (0, H/2) right; Side-by-Side = (W/2, H) with offsets (0, 0) left and (W/2, 0) right. Output eye viewports mirror the same layout at the custom output dimensions (outW, outH).
1b. **Fuel optimization**: the camera ray is left unnormalized (atan2 is scale-invariant), rotation trig functions are skipped when a tilt angle is exactly 0 (cos 0 = 1, sin 0 = 0), and longitude/latitude use a clean-room fast `atan2` instead of built-in trig: for `(y, x)`, with `a = min(|y|,|x|) / max(|y|,|x|)` (guarded at 1e-10), `atan(a) ~= a * (0.9998660 + a^2 * (-0.3302995 + a^2 * (0.1801410 + a^2 * (-0.0851330 + a^2 * 0.0208351))))` (degree-9 odd minimax polynomial, max error ~1.6e-5 rad); reflect by `|y| > |x|` (`pi/2 - atan`), `x < 0` (`pi - angle`) and sign of `y`. Latitude uses `atan2(wy, sqrt(wx^2 + wz^2))`. Axis conventions and formulas are unchanged.
2. **Output eye UV**: for output pixel (x, y), local eye pixel (lx, ly) and eye viewport (VW, VH): `u = (lx + 0.5) / VW`, `v = (ly + 0.5) / VH`; `ndc_x = 2u - 1`, `ndc_y = 1 - 2v`.
3. **Camera ray (Y up, +Z forward, right-handed)**: with `tanH = tan(45 deg) = 1` and aspect `A = VW / VH`: `d_cam = normalize(ndc_x * tanH, ndc_y * tanH / A, 1)`. The center of the output view looks along +Z.
4. **Rotate Projection**: `d_world = Ry(ry) * Rx(rx) * Rz(rz) * d_cam` with `ry, rx, rz` = radians of Projection Tilt Y/X/Z (clamped -360..360; zero angles skip cos/sin):
   - `Rz(rz)`: `(x1, y1, z1) = (dx cos rz - dy sin rz, dx sin rz + dy cos rz, dz)`
   - `Rx(rx)`: `(x2, y2, z2) = (x1, y1 cos rx + z1 sin rx, -y1 sin rx + z1 cos rx)`
   - `Ry(ry)`: `(wx, wy, wz) = (x2 cos ry + z2 sin ry, y2, -x2 sin ry + z2 cos ry)`
   - Positive Y tilt looks right (+X), positive X tilt looks up (+Y), positive Z tilt rolls the camera counterclockwise around the view axis (the horizon rotates clockwise in the image).
5. **Sphere to equirectangular UV**: `lon = atan2(wx, wz)`, `lat = asin(clamp(wy, -1, 1))`. For 360 formats: `us = mod(lon / (2*pi) + 0.5, 1)` (seamless longitude wrap), `vs = clamp(0.5 - lat / pi, 0, 1)`. For VR 180: `us = lon / pi + 0.5`; the pixel is valid only inside `0 <= us <= 1` (otherwise output premultiplied transparent 0,0,0,0), `vs = clamp(0.5 - lat / pi, 0, 1)`.
6. **Source pixel coordinate**: `px = srcOffX + clamp(us * srcEyeW - 0.5, 0, srcEyeW - 1)`, `py = srcOffY + clamp(vs * srcEyeH - 0.5, 0, srcEyeH - 1)`.
7. **Sampling**: 4 bilinear source taps (RGBA, filter 1, clamp wrap because longitude wrap and eye bounds are handled in px/py). Bilinear interpolation of premultiplied RGBA is valid and keeps edges clean.
8. **Detail-preserving upscale**: magnification `m = VW / srcEyeW`. Sharpen amount `a = 0.5 * clamp((m - 1) / 2, 0, 1)` (0 when m <= 1, up to 0.5 at 3x and above). The detail signal is the green-channel high-pass (green is the dominant 0.7152 luma term, avoiding 2 extra channel taps per neighbor): `lc = cg`, and `gm, gp, gu, gd` are green samples bilinearly tapped at one source pixel left/right/up/down (clamped to the source eye viewport; 4 additional bilinear samples only when a > 0). High-pass `hp = cg - 0.25*(gm + gp + gu + gd)`, delta `delta = a * hp`. Output channels: `a_out = clamp(ca, 0, 1)`, `r = clamp(clamp(cr + delta, 0, 1), 0, a_out)`, same for g/b. Alpha is not sharpened. Total sampling is at most 8 bilinear sample calls per pixel (4 center + 4 green neighbors), well under the 17-25 bilinear samples/px cap; no passes, buffers, state or extra inputs are used.
9. **Output**: `output { format = rgba8; width = clamp(round(Output Frame Width), 1, 16384); height = clamp(round(width * ratio), 1, min(16384, floor(67108864 / width))); offset_x = 0; offset_y = 0; }`. Bounds origin is always (0, 0); the CLI writes the full custom-sized frame.
10. **Defaults / identity**: with Input Format Equirectangular 360, tilts 0, Output Frame Width 192 and Output Frame Ratio Unchanged on a 64x64 source the output is 192x192 (3x upscale, detail sharpening active), center pixel looks along +Z (equirectangular u=0.5, v=0.5); on a 2:1 equirectangular source with Output Frame Width 192 and Unchanged the output is 192x96. Straight ahead equals the source center.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_format | enum | "Equirectangular 360" | Equirectangular 360, VR 180, Stereoscopic Over/Under, Stereoscopic Side-by-Side | Format of the 360 footage and eye layout. |
| output_frame_width | int | 192 | 16..16384 (px) | Horizontal resolution of the flat output frame. |
| output_frame_ratio | enum | "Unchanged" | Unchanged, 16:9, 4:3, 1:1, 9:16, 21:9 | Aspect ratio of the flat output frame. |
| projection_tilt_y | float | 0 | -180..180 (degrees) | Left-right (yaw) rotation of the camera view; positive looks right. |
| projection_tilt_x | float | 0 | -180..180 (degrees) | Up-down (pitch) rotation of the camera view; positive looks up. |
| projection_tilt_z | float | 0 | -180..180 (degrees) | Roll around the center view axis; positive rolls the camera counterclockwise. |

## Output and bounds

- Manifest output: `{"formats":["rgba8"],"dimensions":"custom"}`.
- Output width = Output Frame Width; output height = Output Frame Ratio applied to that width; both rounded and capped as above. Custom output dimensions always apply, even when they happen to equal the source size.
- Bounds origin (`offset_x`, `offset_y`) is always (0, 0). PNG/JPEG/WebP single-frame outputs are encoded at the custom output dimensions; multi-frame renders apply the effect sequentially and require identical dimensions on every frame (all presets are static in size unless Output Frame Width is keyframed).

## Presets

| Preset | Output size (64x64 source) | Pixels | What it exercises |
| --- | --- | --- | --- |
| centered_360_16x9 | 256x144 | 36,864 | Default forward 360 view, fixed 16:9 ratio, resize. |
| look_right_90 | 192x192 | 36,864 | Yaw +90 degrees (right), Unchanged output, 3x upscale with detail sharpening. |
| look_up_45 | 192x192 | 36,864 | Pitch +45 degrees (up), 1:1 ratio. |
| rolled_cinema_21x9 | 288x123 | 35,424 | Yaw -20, roll +25, 21:9 ratio. |
| vr180_flat | 192x192 | 36,864 | VR 180 input panned 60 degrees right so the right edge looks outside the 180-degree hemisphere and turns transparent; 3x upscale. |
| stereo_ou_flat | 192x192 | 36,864 | Stereo Over/Under input and Over/Under flat output (192x96 per eye), yaw 30, pitch 10. |
| stereo_sbs_flat | 256x144 | 36,864 | Stereo Side-by-Side input/output (128x144 per eye), yaw -30, 16:9. |
| tilted_wide_320 | 320x137 | 43,840 | Largest preset: wide resize/upscale with all three tilts. |

## Limits, caps and approximations

- Host limits: max output dimension 16384, max output 256 MiB, fuel 200M per frame. Measured in this SDK, the shader costs about 3.8k fuel per output pixel, so the 200M fuel budget permits roughly 50,000 output pixels per frame (tests pass up to 232x232 = 53,824 px and fail at 240x240 = 57,600 px; tilted paths are within the same envelope). The default (36,864 px) and all presets (largest 320x137 = 43,840 px) stay inside the budget; larger Output Frame Width values can exceed fuel and fail typed `invalid_state`.
- At most 8 bilinear sample calls per pixel in the upscale path (4 in the downscale path); 0 passes; 0 state bytes; 0 extra inputs; 3 fn helpers. Rotation trig (cos/sin) is evaluated only for non-zero tilts; longitude/latitude use the fast minimax atan2 above.
- Neighbor taps for detail sharpening clamp at the eye viewport edges instead of wrapping across the longitude seam; the seam itself wraps exactly. Sharpening can add mild halos at high zoom, limited to +-0.5 of the green-channel high-pass; alpha is never sharpened and RGB is clamped to alpha so premultiplication stays valid.
- Stereo output preserves the input stereo layout; each eye is half of the flat frame, so per-eye aspect uses half width (Side-by-Side) or half height (Over/Under). There is no barrel/perspective distortion correction and no rectilinear-to-equirect FOV parameter beyond the fixed 90-degree horizontal lens.
