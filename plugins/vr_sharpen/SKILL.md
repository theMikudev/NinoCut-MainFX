---
name: mainfx-vr-sharpen
description: mainfx-vr-sharpen usage notes for the NinoCut MainFX suite.
---

# VR Sharpen

Use `com.themikudev.mainfx.vr_sharpen` for spherically aware sharpening of 360/VR equirectangular footage.

- Parameters: `sharpen_amount` (0..100, default 50; 0 = identity, gain = 2*amount/100), `frame_layout` ("Monoscopic", "Stereoscopic Over/Under", "Stereoscopic Side-by-Side"), `horizontal_fov` (1..360, default 360), `vertical_fov` (1..180, default 180).
- Presets: subtle (20), standard (50), crisp (100), vr180_detail (60, 180x180 FOV), stereo_ou (50, Over/Under), stereo_sbs (50, Side-by-Side).
- 5-tap cross spherical unsharp mask: center + 4 one-eye-pixel spherical neighbors (east/west tangent offset cos(lat)*du, north/south dv), L = (4C+E+W+N+S)/8, out = C + k*(C-L), RGB only, alpha kept, RGB clamped to alpha.
- 4 bilinear neighbor samples per channel per pixel, single shader; safe at 64x64 and HD.
- Example: `--effect-plugin com.themikudev.mainfx.vr_sharpen --effect-preset vr180_detail`.
