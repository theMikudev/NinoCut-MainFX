---
name: vr-sphere-to-plane-usage
description: When and how to use the VR Sphere to Plane (native After Effects effect) plugin com.themikudev.mainfx.vr_sphere_to_plane.
---

# VR Sphere to Plane (native After Effects effect)

Use `com.themikudev.mainfx.vr_sphere_to_plane` (catalog `fx-native-vr-sphere-to-plane`) to flatten 360 equirectangular or VR 180 sphere footage into a rectilinear 2D view with a custom output size. The source layer is the sphere footage; the output frame is the flat view, resized to `output_frame_width` x height from `output_frame_ratio` with bounds origin (0, 0). This plugin is not for node plugin effects because its custom output changes dimensions; use it as a global `--effect-plugin`.

## Controls

- `input_format`: "Equirectangular 360" (default, longitude wraps), "VR 180" (outside the front 180 hemisphere is transparent), "Stereoscopic Over/Under" or "Stereoscopic Side-by-Side" (flat output keeps the same stereo layout, each eye rendered independently).
- `output_frame_width`: 16..16384 px, default 192. Larger values give a higher-resolution flat view, but the host fuel budget (200M per frame, ~3.8k fuel/px) keeps practical flat frames to roughly 50,000 pixels (e.g. 224x224 max; safest around 192x192 or wide ratios up to 320x137).
- `output_frame_ratio`: "Unchanged" (source aspect), "16:9", "4:3", "1:1", "9:16", "21:9".
- `projection_tilt_y`: yaw, -180..180 degrees, positive looks right.
- `projection_tilt_x`: pitch, -180..180 degrees, positive looks up.
- `projection_tilt_z`: roll, -180..180 degrees, positive rolls the camera counterclockwise around the view axis.

## Recommended settings

- Start with `--effect-preset centered_360_16x9` (256x144 forward view) or `--effect-preset vr180_flat` (192x192) for VR 180 footage.
- Pan across the sphere by animating `projection_tilt_y` with `ease` or `linear` keyframes (keep output size constant: do not keyframe `output_frame_width` for multi-frame renders).
- Stereo footage: `--effect-preset stereo_ou_flat` or `stereo_sbs_flat`; the flat output preserves the stereo layout.
- Keep the computed output frame inside fuel: output height is clamped to 16384 and to floor(67,108,864 / width) pixels, but fuel 200M/frame allows only about 50,000 output pixels. The default 192 px and all presets (largest 320x137) are fuel-safe.
- For textures with fine detail use `output_frame_width` larger than the source eye width (within the pixel budget); automatic green-channel detail sharpening (up to 0.5) turns on when upscaling. Alpha is never sharpened.
