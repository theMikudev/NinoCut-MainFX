---
name: mainfx-bcc-channel-blur-yuv
description: mainfx-bcc-channel-blur-yuv usage notes for the NinoCut MainFX suite.
---

# BCC+ Channel Blur YUV

Use `com.themikudev.mainfx.bcc_channel_blur_yuv` (clean-room BCC+ Channel Blur YUV) to blur luma Y, chroma U, chroma V and Alpha independently. RGB is converted to full-range BT.709 YUV in a first rgba32f pass, then each channel is blurred with separable horizontal/vertical passes and converted back.

- `blur` (0..60 px, default 10): master sigma; `blur_x`, `blur_y` (0..2, default 1): axis multipliers; effective sigma per channel = blur * axis multiplier * channel multiplier, capped at 240 px.
- `blur_luma_y`, `blur_u`, `blur_v`, `blur_alpha` (0..2, default 1): per-channel multipliers; 0 leaves that channel sharp (e.g. Y=0 gives chroma-only blur; U=V=0 gives luma-only).
- `blur_quality`: Pyramid (default, 3-tap tent), Box (3-tap uniform), Pyramid Smoother (5-tap B-spline), Gaussian (5-tap variance-matched).
- `edge_mode`: Repeat (default), Reflect, Transparent (outside taps contribute zero; borders fade).
- `mix_with_original` (0..100 %, default 0): 0 = filtered, 100 = original; animate for fades.
- `use_matte` (default false) + optional `--effect-input matte=matte.png`: restricts the effect (white = full effect, black = original).
- `allow_resizing` and `gpu_rendering` are accepted host-only no-ops.
- YUV matrix: Y = 0.2126 R + 0.7152 G + 0.0722 B; U = (B - Y)/1.8556; V = (R - Y)/1.5748; inverse R = Y + 1.5748 V, G = Y - 0.187324 U - 0.468124 V, B = Y + 1.8556 U. RGB is clamped to alpha in the premultiplied output.
- Cost: up to 4 + 20 + 20 + 4 taps/pixel (yuv pass, horizontal, vertical, final); presets: soft_pyramid, fast_box, smooth_pyramid, gaussian_soft, chroma_blur, luma_only, horizontal_streak, transparent_edges, reflect_mix, u_only_chroma.
