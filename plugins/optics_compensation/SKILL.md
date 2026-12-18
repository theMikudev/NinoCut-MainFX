---
name: mainfx-optics-compensation
description: mainfx-optics-compensation usage notes for the NinoCut MainFX suite.
---

# Optics Compensation

Use `com.themikudev.mainfx.optics_compensation` to add or remove lens distortion (barrel/fisheye bulge or pincushion correction).

- `field_of_view` (degrees, 0..150, default 40): larger = stronger distortion; 0 = identity. Adobe's documented wide-angle removal example is FOV 40 + `reverse_lens_distortion: true`.
- `reverse_lens_distortion`: false adds barrel distortion; true removes barrel distortion (stretches content outward) and activates `resize`.
- `fov_orientation`: Horizontal (FOV spans the layer width, default), Vertical (spans height), Diagonal (spans the full diagonal).
- `view_center` normalized vec2 (default [0.5, 0.5]) moves the optical center for off-center/custom lenses.
- `optimal_pixels`: auto-zooms so the farthest frame corner maps to the matching source corner (no wasted pixels, no transparent corners). FOV becomes non-reversible while on.
- `resize`: Off, Max 2X, Max 4X, Unlimited; only active with Reverse. NinoCut keeps output dimensions fixed, so Resize zooms sampling out within the same frame to fit stretched pixels instead of growing layer bounds (bounded to 16x).

Presets: remove_wide_angle, clean_corners, fisheye_bulge, vertical_correct, offcenter_unlimited. Samples outside the source frame are transparent. Bilinear premultiplied sampling; alpha is distorted with RGB.
