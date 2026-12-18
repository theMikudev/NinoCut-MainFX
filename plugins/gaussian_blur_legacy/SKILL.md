---
name: mainfx-gaussian-blur-legacy
description: mainfx-gaussian-blur-legacy usage notes for the NinoCut MainFX suite.
---

# Gaussian Blur (Legacy)

Use `com.themikudev.mainfx.gaussian_blur_legacy` for the obsolete After Effects Gaussian Blur (Legacy) effect.

- Controls (Adobe does not individually document Legacy controls; these are NinoCut choices): blurriness (0..30, default 10; sigma = blurriness/2), blur_dimensions (Horizontal and Vertical, Horizontal, Vertical), repeat_edge_pixels (bool, default true).
- Formula: shared fuel-bounded 5-tap separable Gaussian, identical to gaussian_blur: two rgba32f passes on premultiplied RGBA, offsets -2..+2 sigma, normalized Gaussian weights [0.1353, 0.6065, 1.0, 0.6065, 0.1353], bilinear taps; out-of-frame taps clamp when repeat_edge_pixels is on, otherwise contribute zero (weights stay in denominator).
- Documented cap: blurriness <= 30 keeps per-pixel sampling bounded for the 200M fuel budget.
- Presets: soft_5, strong_20, horizontal_8, vertical_8, edge_fade.
- No extra inputs. Output is rgba8, same dimensions.
