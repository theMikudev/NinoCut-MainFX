---
name: mainfx-bcc-channel-blur
description: mainfx-bcc-channel-blur usage notes for the NinoCut MainFX suite.
---

# BCC+ Channel Blur

Use `com.themikudev.mainfx.bcc_channel_blur` (clean-room BCC+ Channel Blur) to blur R, G, B and A independently with a shared blur amount, per-axis X/Y scaling and four quality styles.

- `blur` (0..60 px, default 10): master sigma in pixels.
- `blur_x`, `blur_y` (0..2, default 1): horizontal / vertical multipliers.
- `blur_red`, `blur_green`, `blur_blue`, `blur_alpha` (0..2, default 1): per-channel multipliers; 0 leaves that channel sharp. Effective sigma per axis = blur * axis multiplier * channel multiplier (capped at 240 px).
- `blur_quality`: Pyramid (default, 3-tap tent), Box (3-tap uniform), Pyramid Smoother (5-tap quadratic B-spline), Gaussian (5-tap variance-matched Gaussian).
- `edge_mode`: Repeat (default, clamp), Reflect (mirror), Transparent (outside taps contribute zero, borders fade to transparent).
- `mix_with_original` (0..100, default 0): 0 = filtered, 100 = original source; animate for fades.
- `use_matte` (default false) + optional `matte` input: restricts the effect (white = full effect, black = original) as a simplified Pixel Chooser stand-in.
- `allow_resizing` and `gpu_rendering` are accepted host-only controls with no effect in NinoCut (dimensions always same, shader always 32-bit float).
- Alpha is blurred independently via `blur_alpha`; input/output are premultiplied RGBA8. Cost: 24 bilinear taps/pixel for Box/Pyramid, 40 for Pyramid Smoother/Gaussian, plus 4 nearest matte taps when `use_matte` is on.
- Presets: soft_pyramid, fast_box, smooth_pyramid, gaussian_soft, red_blur_only, chroma_cyan_blur, horizontal_streak, transparent_edges, reflect_mix, half_mix_box.
