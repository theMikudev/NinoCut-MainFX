---
name: mainfx-vr-blur
description: mainfx-vr-blur usage notes for the NinoCut MainFX suite.
---

# VR Blur

Use `com.themikudev.mainfx.vr_blur` to blur 360/VR equirectangular footage spherically (uniform angular blur, pole-aware, seam-wrapped).

- Parameters: `blurriness` (0..60 degrees Gaussian sigma, default 10; 0 = identity), `frame_layout` ("Monoscopic", "Stereoscopic Over/Under", "Stereoscopic Side-by-Side"), `horizontal_fov` (1..360, default 360), `vertical_fov` (1..180, default 180).
- Presets: gentle (4), medium (10), strong (24), vr180_soft (4, 180x180 FOV), stereo_ou (8, Over/Under), stereo_sbs (8, Side-by-Side).
- 13 bilinear taps per channel per pixel (3x3 tangent grid + 4 axial taps at +-2 sigma), fixed cost, 1 pass/shader; safe at 64x64 and HD.
- Stereo layouts process each half (top/bottom or left/right) as an independent eye; no cross-eye sampling.
- Example: `--effect-plugin com.themikudev.mainfx.vr_blur --effect-preset vr180_soft`.
