---
name: mainfx-radial-blur
description: mainfx-radial-blur usage notes for the NinoCut MainFX suite.
---

# Radial Blur

Use `com.themikudev.mainfx.radial_blur` for spin (rotational) or zoom (radial streak) motion blur around a point.

- `blur_type`: Spin (arcs around Center) or Zoom (radial lines through Center).
- `center` normalized vec2 (default [0.5, 0.5]); multiplied by layer width/height; animatable.
- `amount` 0..360 (default 10): for Spin it is the full rotation sweep in degrees; for Zoom it is the full radial sweep length in pixels. Amount 0 returns the exact source.
- `quality` int samples 4..32 (default 16): uniform samples across the sweep. Low values are faster with visible stepping; 16-32 is typical, 64 for final quality.
- Bilinear premultiplied sampling with clamped edges; alpha blurs with RGB. Zoom keeps the exact center pixel sharp.

Presets: soft_spin, motion_spin, extreme_spin, zoom_punch, zoom_offcenter. Animate `amount` for ramping blur in/out, or `center` to follow a subject.
