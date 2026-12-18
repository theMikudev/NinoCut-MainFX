---
name: mainfx-bcc-blur
description: mainfx-bcc-blur usage notes for the NinoCut MainFX suite.
---

# BCC+ Blur

Use `com.themikudev.mainfx.bcc_blur` for soft-focus / lens-diffusion blur with selectable Blur Quality (Box, Pyramid, Pyramid Smoother, Gaussian; default Gaussian), master `blur` in px (0..60, default 12), per-axis multipliers `blur_x`/`blur_y` (0..2, default 1), `edge_mode` (Transparent, Repeat default, Reflect), and `mix_with_original` 0..100% (0 = filtered, 100 = original). `allow_resizing` and `gpu_rendering` are accepted as host-only no-ops. Two separable passes, max 7 bilinear taps per axis (5 for Box/Pyramid), premultiplied RGBA (alpha blurred with RGB), RGBA8 output clamped 0..1. Presets: soft_focus, fast_box, pyramid_diffusion, pyramid_smoother, horizontal_streak, vertical_mist, transparent_soft, reflect_soft, half_mix_box.
