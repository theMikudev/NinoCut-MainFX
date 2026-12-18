---
name: mainfx-vr-rotate-sphere
description: mainfx-vr-rotate-sphere usage notes for the NinoCut MainFX suite.
---

# VR Rotate Sphere

Use `com.themikudev.mainfx.vr_rotate_sphere` to pan, tilt and roll equirectangular VR footage (mono or stereo) with spherical-correct sampling.

- Controls: `frame_layout` (Monoscopic / Stereoscopic Over/Under / Stereoscopic Side-by-Side), `invert_rotation` (negates all angles), `tilt_x` (X axis, +-180 deg), `pan_y` (Y axis, +-180 deg; positive turns sphere right), `roll_z` (Z axis, +-180 deg; horizon roll), `horizontal_fov`/`vertical_fov` (default 360/180; use 180/180 for VR180).
- Sampling: content rotation Ry(pan)*Rx(tilt)*Rz(roll), inverse on the output eye ray, bilinear source lookup with longitude wrap and latitude clamp inside the same eye half. Zero angles = pixel-exact identity.
- Presets: `pan_45`, `tilt_25`, `roll_30`, `invert_pan_45`, `stereo_sbs_pan_40`, `stereo_ou_roll_15`, `vr180_pan_30`, `polar_tilt_90`.
- Keyframe `pan_y`/`tilt_x`/`roll_z` for camera moves; use `polar_tilt_90` to inspect the poles. For VR180 footage set both FOV values to 180 so the angular mapping matches the lens.
