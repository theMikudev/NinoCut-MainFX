---
name: mainfx-bcc-directional-blur
description: mainfx-bcc-directional-blur usage notes for the NinoCut MainFX suite.
---

# BCC+ Directional Blur

Use com.themikudev.mainfx.bcc_directional_blur for clean-room directional (line) blur with independent X/Y, RGBA channel and edge controls.

- Controls: direction (deg, clockwise from +X), blur_quality (Box, Pyramid, Pyramid Smoother, Gaussian), blur (line length 0..100 px), blur_x / blur_y (axis scales 0..4), blur_red / blur_green / blur_blue / blur_alpha (channel multipliers 0..4), edge_mode (Transparent, Repeat, Reflect), mix_with_original (0..1, 1 = fully filtered). allow_resizing and gpu_rendering are host-only no-ops kept for control parity.
- Formula: each channel averages N weighted bilinear taps (Box 7, Pyramid 7, Pyramid Smoother 9, Gaussian 11) along q = pixel + (cos*d blur*bx*mc, sin*d blur*by*mc) * t with t in [-0.5, 0.5]; weights are uniform, triangular, trapezoidal or exp(-18 t^2), normalized; output = mix(source, filtered, mix_with_original).
- Direction 0 = horizontal, 90 = vertical; blur is the full line extent (+/- blur/2). Blur X/Y scale the x/y components of the kernel vector, so at Direction 0 Blur Y has no effect. channel_split is a ready example of per-channel lengths.
- Use Transparent edge mode for dissolves/fades at frame borders (edges fade to transparent); Repeat or Reflect keep opaque edges.
- Presets: horizontal_streak, vertical_motion, diagonal_soft, box_fast, pyramid_fast, channel_split, soft_mix; default is Gaussian, Direction 0, Blur 10 px, Repeat. Animate direction/blur for motion streaks. Output is premultiplied RGBA8 with RGB clamped to alpha.
