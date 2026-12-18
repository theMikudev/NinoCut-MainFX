---
name: mainfx-fast-blur
description: mainfx-fast-blur usage notes for the NinoCut MainFX suite.
---

# Fast Blur

Use `com.themikudev.mainfx.fast_blur` for separable Gaussian-approximation blur on premultiplied RGBA (sigma = blurriness / 2, blurriness 0..30, default 10). `blur_dimensions` picks Horizontal and Vertical (default), Horizontal, or Vertical. `repeat_edge_pixels` (default true) clamps outside samples to edge pixels; when false outside pixels contribute zero and edges fade. Alpha is blurred with premultiplied RGB. Presets: soft_5, strong_20, horizontal_8, vertical_8.
