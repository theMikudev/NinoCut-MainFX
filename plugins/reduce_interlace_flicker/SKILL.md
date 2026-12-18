---
name: mainfx-reduce-interlace-flicker
description: mainfx-reduce-interlace-flicker usage notes for the NinoCut MainFX suite.
---

# Reduce Interlace Flicker

Use `com.themikudev.mainfx.reduce_interlace_flicker` to reduce interlace flicker with a vertical-only 5-tap Gaussian blur. One parameter: `softness` (0..20 px, default 1.0, interpreted as Gaussian sigma; 0 is identity). Horizontal detail is unaffected; edges clamp and premultiplied RGBA is blurred together. Presets: light (0.75), standard (1.0), strong (2.5), very_strong (5.0). Keep Softness around 0.75-2.5 for typical footage; higher values visibly soften vertical detail.
