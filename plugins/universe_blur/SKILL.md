---
name: mainfx-universe-blur
description: mainfx-universe-blur usage notes for the NinoCut MainFX suite.
---

# Blur

Clean-room remake of Universe Blur (`com.themikudev.mainfx.universe_blur`): rotated anisotropic Gaussian blur on premultiplied RGBA with 18 bilinear taps/pixel.

- Controls: `blur_width` (0..2000 px, default 20), `blur_height` (0..500 px, default 20), `proportional` (default true: height = width and width capped at 500), `angle` (0..360 degrees, default 0), `apply_linear` (default false).
- Sigma per axis = effective size / 2; size 0 disables that axis; both 0 is identity. Edges clamp (replicate); alpha blurs with premultiplied RGB.
- `apply_linear` decodes Rec.709 video gamma to linear before blurring and leaves output linear (brighter, less black smearing).
- Presets: `h_blur` (horizontal-only blurred-vision look), `soft_focus`, `heavy_blur`, `angled_line`, `linear_light`.
- No extra inputs. Best for soft focus, directional smear, and animated blurred-vision looks (animate `blur_width` with keyframes).
