---
name: mainfx-channel-blur
description: mainfx-channel-blur usage notes for the NinoCut MainFX suite.
---

# Channel Blur

Use `com.themikudev.mainfx.channel_blur` to blur RGBA channels separately. Set `red_blurriness`, `green_blurriness`, `blue_blurriness`, `alpha_blurriness` (1..30, sigma=value/2; default 0). `blur_dimensions` Horizontal and Vertical / Horizontal / Vertical; `repeat_edge_pixels` toggles edge clamp vs zero outside. Presets: soft_alpha, soft_blue, chromatic_edges.
